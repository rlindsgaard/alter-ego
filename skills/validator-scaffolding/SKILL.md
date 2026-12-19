---
name: validator-scaffolding
description: Use when adding, standardizing, or troubleshooting repository validators such as static analysis, linting, formatting, or tests, especially when wiring them to Git hooks (pre-commit, Husky, or native hooks), CI, or agent tools. Keep validation behavior in one canonical command and integrations as thin adapters.
---

# Repository Validator Scaffolding

Use this skill when adding or reorganizing repository checks such as static analysis, formatting, linting, tests, or policy validation. The goal is to make every caller invoke the same authoritative validation behavior without duplicating its rules.

## Core design

Create one repository-owned, documented entry point for validation, for example:

```text
scripts/validate --staged
scripts/validate --all
scripts/validate --files path/to/file another/file
```

Adapt the language, path, and options to the repository. The command should:

- Own the selection and orchestration of validators, their configuration, and the meaning of success or failure.
- Accept explicit, documented modes for the input set. Make the default safe and unsurprising; do not silently treat an empty or invalid file list as a successful full scan.
- Return exit status `0` only when the requested validation passes, and a nonzero status when checks fail or cannot run. Print actionable diagnostics and preserve useful exit status from underlying tools.
- Be callable from a clean shell at the repository root, with dependencies and required setup documented.
- Avoid changing files unless the command is explicitly a fixing/formatting mode. Keep a check-only mode suitable for hooks, CI, and agents.
- Handle paths as arguments, not interpolated shell text. Preserve spaces and unusual characters; avoid parsing newline-delimited filenames where Git can provide NUL-delimited paths.

If existing package scripts or task runners already provide this contract, reuse them instead of adding another layer. Keep the validator implementation and its rule configuration in one authoritative place.

## Thin adapters

Every integration should delegate to the canonical command. Adapter-specific configuration may choose *when* to run and *which inputs* to pass; it should not reimplement validation rules, tool versions, or result interpretation.

| Adapter | Best fit | Setup and tradeoffs |
| --- | --- | --- |
| Built-in Git hooks | Minimal dependencies, custom repository conventions, or full control over hook behavior | Hooks are executable programs in `$GIT_DIR/hooks` by default, or in the configured `core.hooksPath`. Git does not automatically install a repository's versioned hook files for every clone. Provide an explicit, safe setup mechanism and keep the actual hook a small delegator. |
| [pre-commit](https://pre-commit.com/) | Language-agnostic repositories that want declarative hook configuration, staged-file filtering, and managed hook installation | Describe the hook in `.pre-commit-config.yaml` and install it with `pre-commit install`. A local hook can call the repository command. Choose `pass_filenames` deliberately: pass filenames when the validator accepts a file list; disable filename passing when the command selects staged files itself. |
| [Husky](https://typicode.github.io/husky/) | JavaScript/Node.js repositories already managing developer tooling with a package manager | Put only a delegating command in `.husky/pre-commit`; use the documented package-manager setup (commonly `prepare`). Keep scripts POSIX-compatible where possible and account for GUI clients' different `PATH`. |
| CI | Required, consistent enforcement for contributions and merges | Invoke the same documented command used locally. Local hooks can be absent or bypassed, so hooks are a feedback mechanism, not the authoritative enforcement boundary. |
| Agent tool or agent configuration | Let an agent request a check through an explicit, bounded interface | Have the tool invoke the canonical command and report its real outcome. Do not copy validator logic into the tool implementation or a prompt. |

Do not install multiple competing hook managers for the same event without a specific need. If repository constraints require more than one, make their ownership and execution order explicit and ensure each reaches the same command.

## Example adapters

These are illustrative delegators; adapt setup to the repository and keep all check logic in `scripts/validate`.

**pre-commit** — let the command select staged files itself:

```yaml
repos:
  - repo: local
    hooks:
      - id: repository-validation
        name: Repository validation
        entry: ./scripts/validate --staged
        language: system
        pass_filenames: false
```

Install with `pre-commit install`. If the canonical command instead accepts changed paths, configure the hook to pass filenames and make that command mode explicit.

**Husky**:

```sh
# .husky/pre-commit
./scripts/validate --staged
```

**Built-in Git hook** — version the hook outside `.git`, configure Git to use it, and mark it executable:

```sh
# .githooks/pre-commit
#!/bin/sh
exec ./scripts/validate --staged
```

```sh
git config core.hooksPath .githooks
chmod +x .githooks/pre-commit
```

Document the local `core.hooksPath` setup; do not assume configuring it in one clone configures other contributors' clones.

**Agent tool** — an MCP tool definition can expose a constrained mode rather than arbitrary commands:

```json
{
  "name": "validate_repository",
  "description": "Run the repository's canonical validator.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "mode": {
        "type": "string",
        "enum": ["staged", "all"]
      }
    },
    "required": ["mode"],
    "additionalProperties": false
  }
}
```

The tool implementation maps `mode` to an argument such as `scripts/validate --staged` or `scripts/validate --all`. An agent with shell access can invoke the same command directly; do not give it a parallel validator implementation in its instructions.

**CI** should invoke the full required scope directly, for example `./scripts/validate --all`, and fail the job when the command exits nonzero.

## Hook and input semantics

Decide what each check validates before choosing a hook:

- **Staged changes:** Useful for fast pre-commit feedback. Ensure the check examines the intended staged content and does not accidentally validate unrelated unstaged edits.
- **Changed paths:** Useful for targeted checks. Define how deleted, renamed, generated, ignored, and unsupported files are handled. Quote or pass filenames as separate arguments.
- **Whole repository:** Useful for checks that need global context or for CI. Avoid making a slow full scan an unexpectedly frequent local hook.

Use a fast, deterministic subset in local hooks when that improves feedback time; run the complete required checks in CI. Keep the actual rules consistent. If local and CI checks intentionally differ in scope, state the difference and ensure the local mode is not presented as equivalent to full CI validation.

Git hooks can be skipped (for example with Git's no-verify options or a tool-specific disable setting), and many clones will not have hooks installed. Document supported setup and any intentional bypass process. Never rely on local hook execution as the only enforcement of a required rule.

## Agent tools

Treat an agent-facing validator as another caller of the same command, not as another implementation of the checks.

For an [MCP tool](https://modelcontextprotocol.io/specification/2025-11-25/server/tools):

- Declare the MCP `tools` capability. Give the tool a unique, descriptive name (1-128 characters using the specification's recommended character set) and a description that explains when to use it and what it validates.
- Define a valid `inputSchema`; accept only the modes and parameters the validator supports. Prefer an enum for modes and a list of paths over a free-form shell command.
- If returning structured results, define an `outputSchema` and keep results conformant. Include a clear pass/fail outcome, summary, and diagnostics or findings as appropriate.
- Invoke the canonical command with a process argument array, not a shell string assembled from model-provided input. Validate inputs and constrain paths to the intended repository.
- MCP clients discover and invoke tools through `tools/list` and `tools/call`. Distinguish a completed validation that found violations from a tool invocation failure: report findings as a failed check, and report missing dependencies, invalid arguments, and execution failures explicitly rather than disguising them as a pass.
- Keep the operation read-only by default. A separate fix operation should be explicit and should not be exposed as an incidental effect of validation.
- Preserve the host's approval and denial controls for tool invocation; a tool declaration is not a reason to grant unrestricted execution.

For agent formats that declare allowed tools (for example, a repository custom-agent file), grant only the required execution capability and tell the agent which repository command and mode to invoke. Prefer an existing, constrained shell or validator tool over adding a second tool implementation. Tool descriptions and agent instructions should explain that a failed check is not a successful result.

## DRY without over-abstraction

Apply DRY to the shared validation knowledge: tool configuration, rules, ordering, and the authoritative interpretation of results belong in one place. Hook files, pre-commit configuration, Husky scripts, CI jobs, and agent tool definitions are different adapters; their small invocation declarations are not harmful duplication when they all delegate to the same entry point.

Do not:

- Copy and maintain separate command sequences or rule sets in every adapter.
- Make an adapter a second orchestrator that silently omits checks or changes their meaning.
- Add a generic framework solely to eliminate a few short, stable adapter lines.
- Force genuinely independent checks or domains into one abstraction merely because their commands look similar.

Keep the shared command focused and stable. Extract a reusable helper only when the behavior is genuinely shared, has a clear owner, and is likely to change for the same reason.

## Scaffold workflow

1. Inspect existing scripts, package/task commands, CI workflows, hook managers, validator configuration, and repository conventions. Reuse an existing entry point if it already has the needed behavior.
2. Define the command's input modes, expected dependencies, working directory, output, mutation policy, and exit semantics.
3. Implement or consolidate the command and its rule configuration. Keep check-only behavior safe and make failures visible.
4. Configure only the adapters the repository needs. Each adapter should pass explicit arguments to the canonical command and contain no independent validation logic.
5. Add or update setup instructions for installing local hooks, including any required executable bit, package-manager lifecycle, or Git configuration.
6. Verify each adapter reaches the same command and produces the same result for a passing case and a failing case. Also verify the documented modes select the intended files and do not modify files unexpectedly.
7. Run the full required validator from CI or its equivalent. Treat local hooks as early feedback, not a substitute for required CI checks.

## Review checklist

- Is there one documented, versioned command that owns validation behavior?
- Do Git hooks, pre-commit, Husky, CI, and agent tools delegate instead of duplicating rules?
- Are staged, changed-file, and whole-repository scopes explicit and correct?
- Are missing setup and dependency errors visible and actionable?
- Are path handling and agent-tool inputs bounded and safe?
- Does a violation produce a failing outcome at every adapter?
- Can users understand how hooks are installed, skipped, and enforced in CI?
- Is the design simpler than the alternatives and consistent with existing repository tooling?

## References

- [Git hooks documentation](https://git-scm.com/docs/githooks)
- [pre-commit documentation](https://pre-commit.com/)
- [Husky documentation](https://typicode.github.io/husky/)
- [MCP Tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)
- [GitHub Copilot custom agent configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [DRY, WET, and AHA skill](../dry-principle/SKILL.md)
