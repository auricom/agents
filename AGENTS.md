# Agent instructions

## Tool execution

- If a binary is unavailable on `PATH`, retry the intended command from the
  same working directory with `mise exec -- <binary> <arguments>`.
- Apply the same execution restrictions to commands run through mise.
- If mise also cannot provide the binary, report the blocker. Do not install
  tools or change mise configuration automatically.

## Shell commands for the user

- The user's interactive shell is fish. Write every command meant for the
  user to copy, paste, or run in fish syntax, e.g. `set -x VAR value`,
  `(cmd)` for command substitution, `; and` / `; or` or `&&` / `||`, and
  `if ...; end` blocks.
- Label such code blocks as `fish`, not `bash` or `sh`.
- Use bash or POSIX sh only for files that are explicitly shell scripts, such
  as `*.sh` files, shebang scripts, CI steps, or Makefiles.
- This applies to commands shown to the user. Your own tool calls may use
  whatever shell the tool provides.

## Git commits

Write commit messages following the Angular commit convention:

```text
<type>(<scope>): <summary>

<body>

<footer>
```

- `type` is one of `build`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`,
  `test`, or `chore`.
- `scope` is optional and names the affected area, e.g. `deps` or `ansible`.
- Write the summary in the imperative present tense, lowercase, with no
  trailing period, and keep the header under 100 characters.
- Use the body to explain the motivation for the change, when useful.
- Mark breaking changes with `!` after the type/scope and a
  `BREAKING CHANGE: <description>` footer. Reference issues in the footer,
  e.g. `Closes #123`.

## Pull request merges

- Always squash-merge pull requests, e.g. `gh pr merge --squash`. Never create
  a merge commit or rebase-merge, even if the repository allows it.
- Write the squashed commit message using the Angular convention above.

## Infrastructure safety

Allow infrastructure code edits, linting, syntax checks, validation, and
previews that do not modify managed systems or remote state. Local formatting,
caches, initialization files, and saved plan files are permitted.

### Ansible

- Allow `ansible-lint` and `ansible-playbook --syntax-check`, `--list-tasks`,
  `--list-tags`, and `--list-hosts`.
- Allow `ansible` and `ansible-playbook` in `--check` mode, optionally with
  `--diff`, only after verifying that the selected tasks and plugins will not
  perform writes despite check mode.
- Do not assume `--check` guarantees no changes: tasks with
  `check_mode: false` can still run normally. `--diff` alone is not a dry run.
- Never execute Ansible operations that modify managed systems.
- If uncertain whether an operation can write, do not execute it.

### Terraform

- Allow `fmt`, `validate`, `show`, `providers`, `state list`, and `state show`.
- Allow `plan`, including `-out` for a local plan file.
- Allow `init` only without backend migration or state modification.
- Never execute `apply`, `destroy`, `import`, `refresh`, state mutations,
  workspace mutations, or backend/state migrations.

### Indirect execution

- These restrictions also apply through mise, scripts, task runners,
  Makefiles, containers, subprocesses, and MCP tools.
- Never bypass these restrictions or request approval to execute a prohibited
  operation. Leave execution of those operations to the human.
