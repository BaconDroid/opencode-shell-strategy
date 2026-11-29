# Shell non-interactive strategy

**Context:** OpenCode's shell is non-interactive: no TTY/PTY, so a command that waits for input, launches a pager, or opens an editor hangs until timeout. These rules apply to any comparable headless shell.

## 1. Core rules

1. **No editors or pagers.** `vim`, `nano`, `less`, `more`, `man`, and similar TTY tools are banned.
2. **No interactive modes.** Avoid flags that open an interactive UI, such as `git add -p`, `git rebase -i`, or `bash -i`.
3. **Use command-specific non-interactive flags.** Prefer documented flags (`-y`, `--no-input`, `--no-edit`, `--no-pager`) over generic force.
4. **Fail fast on missing authorization.** When a command cannot run without a password or user choice, use a non-interactive fail-fast form or stop and report.
5. **Prefer OpenCode tools.** Use `Read`, `Write`, and `Edit` for file operations instead of shell text manipulation when they are available.

## 2. Handling prompts

When a command might prompt, choose one of these outcomes. Do not blanket-approve prompts with `yes | …` or heredocs.

- **Authorized non-interactive flag** - if the action is already authorized and the tool provides a non-interactive flag, use it:

```bash
apt-get install -y pkg
npm init -y
pip install --no-input pkg
```

- **Fail-fast with non-interactive mode** - if it needs credentials or a user choice and the tool has a mode that fails visibly, use it:

```bash
sudo -n command
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new -o ConnectTimeout=10 user@host
```

- **Stop visibly** - if the action is not authorized, or no safe non-interactive form exists, stop and report that it needs user input, credentials, or a trusted host.

## 3. SSH and trust

For a new host that is explicitly trusted as a first contact, use `StrictHostKeyChecking=accept-new`: it accepts a previously unknown host key but refuses a changed one. **`StrictHostKeyChecking=no` is prohibited** because it silently accepts changed host keys.

## 4. Privileged commands

Use `sudo -n`: it exits non-zero when the command would require a password. **Do not pipe passwords to `sudo -S` or to any other command.**

## 5. Command reference

| Action | Interactive (BAD) | Non-interactive (GOOD) |
|--------|-------------------|------------------------|
| npm init | `npm init` | `npm init -y` |
| npm install | `npm install` (may need config) | `npm install` (non-interactive by default) |
| apt install | `apt-get install pkg` | `apt-get install -y pkg` |
| pip install | `pip install pkg` | `pip install --no-input pkg` |
| git commit | `git commit` (may open an editor) | `git commit -m "msg"` |
| git merge | `git merge branch` | `git merge --no-edit branch` |
| git pull | `git pull` | `git pull --no-edit` |
| git rebase | `git rebase -i` | `git rebase` |
| git add | `git add -p` | `git add <file>` |
| git log | `git log` (pager) | `git --no-pager log` |
| git diff | `git diff` (pager) | `git --no-pager diff` |
| python | `python` (REPL) | `python -c "code"` |
| node | `node` (REPL) | `node -e "code"` |

- Do not pass a blanket `--yes` or `--force`; `npm init -y` is the documented shorthand for `npm init --yes`.
- Git opens an editor for `commit` without `-m`, and for `merge` or `pull` when a message must be edited: use `--no-edit`, or supply `-m`. `git --no-pager <command>` prefixes the same way as `--no-pager`.
- `rm file` does not prompt; `rm -i` prompts; `rm -f` suppresses errors and never prompts. Verify the target before any destructive command. `cp -i a b` and `mv -i a b` prompt before overwriting; `cp a b` / `mv a b` accept the default, and `cp -f a b` / `mv -f a b` overwrite without asking. `unzip -o file.zip` overwrites without prompting.

## 6. Optional per-command environment variables

Set these for a single command when the tool has no dedicated flag; never set them globally as an anti-hang technique.

| Variable | Value | Effect |
|----------|-------|--------|
| `GIT_TERMINAL_PROMPT` | `0` | Disable git HTTP password prompts |
| `DEBIAN_FRONTEND` | `noninteractive` | Suppress apt/dpkg UI prompts |
| `PIP_NO_INPUT` | `1` | Disable pip interactive prompts |
| `HOMEBREW_NO_AUTO_UPDATE` | `1` | Disable homebrew auto-update during install |

Example: `GIT_TERMINAL_PROMPT=0 git clone https://github.com/example/repo.git`
