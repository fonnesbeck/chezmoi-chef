---
name: shay-mwa
description: Manage dotfiles and secrets with chezmoi. Use for initializing chezmoi, adding/editing configuration files, creating templates for multi-machine setups, encrypting sensitive files, integrating password managers (1Password, Bitwarden, pass, etc.), running scripts during apply, and syncing dotfiles across machines. Triggers on dotfile management, chezmoi commands, configuration templating, or secrets in config files.
---

# Chezmoi Dotfile Management

Chezmoi manages dotfiles across machines with templating, encryption, and password manager integration.

Checked against chezmoi v2.73.0 (released 2026-09-28), including isolated command and non-secret template smoke runs. This skill covers selected workflows; use the [official documentation](https://www.chezmoi.io/) and `chezmoi <command> --help` for the full reference.

## Source, target, and destination state

- Source state: files and templates in `~/.local/share/chezmoi` by default, usually tracked in Git.
- Target state: the desired files computed from source state and this machine's configuration.
- Destination state: the files currently on disk, usually in your home directory.

`add` copies destination files into source state. `edit` changes source state. `diff` compares computed target state with destination state. `apply` updates the destination; it does not commit or push Git changes. See [chezmoi's state model](https://www.chezmoi.io/reference/concepts/).

## Quick Reference

```bash
chezmoi init                    # Initialize
chezmoi add ~/.bashrc           # Add file
chezmoi add --template ~/.zshrc # Add as template
chezmoi add --encrypt ~/.secret # Add encrypted
chezmoi edit ~/.bashrc          # Edit source only
chezmoi edit --apply ~/.bashrc  # Apply this target after editor exits
chezmoi apply                   # Apply all changes
chezmoi diff                    # Preview changes
chezmoi update                  # Pull and apply
chezmoi push                   # Stage, commit, push source changes (v2.73.0+)
chezmoi cd                      # Shell in source dir
```

## Core Workflows

### Initialize on New Machine

From a GitHub repository named `dotfiles`, initialize and review before applying:
```bash
chezmoi init github-username
chezmoi diff
chezmoi apply
```

For a trusted, reviewed repository, install and apply in one command:
```bash
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply github-username
```

Initialization can generate machine-specific configuration and execute commands in templates. `diff` can retrieve secrets and execute template functions; it is not a sandbox for an untrusted repository. Review its source before initialization. See [daily operations](https://www.chezmoi.io/user-guide/daily-operations/).

### Add Files to Management

```bash
chezmoi add ~/.bashrc ~/.zshrc ~/.gitconfig    # Multiple files
chezmoi add -r ~/.config/nvim                  # Directory
chezmoi add --template ~/.bashrc               # As template
chezmoi add --encrypt ~/.ssh/id_rsa            # Encrypted
```

Directory addition is recursive by default. Re-adding an existing target replaces its source with the destination contents; convert an already-managed file with `chattr +template` rather than overwriting a template.

### Edit Managed Files

```bash
chezmoi edit ~/.bashrc          # Edit source; destination is unchanged
chezmoi edit --apply ~/.bashrc  # Apply this target after editor exits
chezmoi edit --watch ~/.bashrc  # Apply edited targets when saved
```

`--apply` and `--watch` require target arguments to apply changes; argument-free `edit` opens the source working tree. See [edit](https://www.chezmoi.io/reference/commands/edit/).

### Capture edits made directly to destination files

```bash
chezmoi re-add ~/.bashrc        # Capture changed non-template files
chezmoi merge ~/.gitconfig     # Three-way merge with a configured merge tool
```

`re-add` preserves encryption attributes but does not overwrite templates. For a templated target, edit the source template or use `merge` to reconcile changes, then inspect `diff`. See [re-add](https://www.chezmoi.io/reference/commands/re-add/) and [merge](https://www.chezmoi.io/reference/commands/merge/).

### Sync Changes

Review source changes and check for literal secrets before committing or pushing. On v2.73.0 or later:

```bash
chezmoi push                   # Stage all source changes, commit, and push
```

This uses the Git repository's configured remote and tracking branch and generates a commit message by default. It does not capture destination-only edits or apply files. For selective staging, a custom commit message, or older versions, use Git explicitly:

```bash
chezmoi cd                      # Enter source directory
git add . && git commit -m "update dotfiles" && git push
exit
chezmoi apply                   # Apply locally
```

Or use chezmoi's git wrapper:
```bash
chezmoi git add .
chezmoi git -- commit -m "update"
chezmoi git push
```

Put Git flags after `--` so chezmoi does not interpret them. `chezmoi update` pulls and applies; to review before applying, use `chezmoi git -- pull --autostash --rebase`, then `chezmoi diff`. See [git](https://www.chezmoi.io/reference/commands/git/) and [push](https://www.chezmoi.io/reference/commands/push/).

## Templating

Create machine-specific configs. See [templates.md](references/templates.md) for selected patterns and the [official templating guide](https://www.chezmoi.io/user-guide/templating/) for details.

Convert to template:
```bash
chezmoi add --template ~/.bashrc
# or
chezmoi chattr +template ~/.bashrc
```

Common patterns:

```bash
# OS-specific
{{ if eq .chezmoi.os "darwin" -}}
export PATH="/opt/homebrew/bin:$PATH"
{{- else if eq .chezmoi.os "linux" -}}
export PATH="/home/linuxbrew/.linuxbrew/bin:$PATH"
{{- end }}

# Hostname-specific
{{ if eq .chezmoi.hostname "work-laptop" -}}
export HTTP_PROXY="http://proxy.company.com:8080"
{{- end }}

# Distro-specific (Linux)
{{ if eq .chezmoi.os "linux" -}}
{{ if eq (get .chezmoi.osRelease "id") "fedora" -}}
alias update="sudo dnf upgrade"
{{ else if eq (get .chezmoi.osRelease "id") "ubuntu" -}}
alias update="sudo apt update && sudo apt upgrade"
{{ end -}}
{{ end -}}
```

Custom variables in `~/.config/chezmoi/chezmoi.toml`:
```toml
[data]
  email = "user@example.com"
  editor = "nvim"
```

Test templates:
```bash
chezmoi execute-template '{{ .chezmoi.os }}'
chezmoi data  # Show all variables
chezmoi cat ~/.bashrc  # Show rendered output
```

Use `.chezmoi.toml.tmpl` to prompt for machine-specific values during initialization and write them into `[data]`; prompt functions are not available in ordinary dotfile templates. The reference shows `promptStringOnce` and testing with `execute-template --init`.

For whole-file exclusions, create `.chezmoiignore` in the source directory. Patterns name destination paths, not encoded source filenames:

```gotemplate
{{ if ne .chezmoi.os "darwin" }}
Library/Application Support/MyApp
{{ end }}
```

`chezmoi ignored` lists ignored targets. See [.chezmoiignore](https://www.chezmoi.io/reference/special-files/chezmoiignore/).

## Secrets Management

Integrate password managers to keep secret values out of source control. See [password-managers.md](references/password-managers.md) for selected integrations and the [official password-manager guides](https://www.chezmoi.io/user-guide/password-managers/).

### 1Password Example

Config (`~/.config/chezmoi/chezmoi.toml`):
```toml
[onepassword]
  command = "op"
  prompt = true
```

Authenticate with the 1Password CLI before use; desktop biometric integration may handle authentication. Do not enable `prompt` on shared machines: session tokens can appear in process arguments. Use `prompt = false` for unattended use and configure `mode = "service"` or `"connect"` when using those authentication methods. See [1Password](https://www.chezmoi.io/user-guide/password-managers/1password/).

Template:
```bash
export GITHUB_TOKEN={{ onepasswordRead "op://Personal/github/token" | shellQuote }}
export AWS_ACCESS_KEY={{ onepasswordRead "op://Work/aws/access-key" | shellQuote }}
```

### Bitwarden Example

```bash
export API_KEY={{ (bitwarden "item" "api-credentials").login.password | shellQuote }}
```

### pass Example

```bash
export SECRET={{ pass "path/to/secret" | shellQuote }}
```

`shellQuote` protects POSIX-shell substitutions from apostrophes and shell expansion; do not wrap raw secret output in literal quotes. In v2.73.0 it doubles literal backslashes, so the shell-assignment examples above are suitable only for values without backslashes. For affected secrets, use application-supported runtime retrieval instead of rendering a shell assignment. Use the target application's format-specific escaping for other formats; prefer runtime retrieval over global shell exports when supported.

Secret functions run whenever their templates are rendered, including `diff`, `cat`, and `execute-template`, not just `apply`. Generated files contain plaintext secrets; use `private_` to remove group/world permissions. Rendered output and `--debug` logs can disclose secrets and session tokens. Use non-secret fixtures for shareable diagnostics and never retain or publish unredacted output.

## Encryption

Encrypt sensitive files stored in source directory.

### Setup with age

```bash
mkdir -p ~/.config/chezmoi
chezmoi age-keygen -o ~/.config/chezmoi/key.txt
```

Config:
```toml
encryption = "age"
[age]
  identity = "~/.config/chezmoi/key.txt"
  recipient = "age1..." # Public key from keygen output
```

Keep the private identity out of the dotfiles repository and back it up securely; other machines need a usable decryption identity. See the [age setup guide](https://www.chezmoi.io/user-guide/encryption/age/).

### Add Encrypted Files

```bash
chezmoi add --encrypt ~/.ssh/id_rsa
chezmoi add --encrypt ~/.aws/credentials
```

Files stored with `encrypted_` prefix, decrypted on apply.

## Run Scripts

Use scripts sparingly and make every script idempotent, including `run_once_` and `run_onchange_` scripts.

Create in source directory:
```bash
chezmoi cd
```

Script naming:
- `run_once_install.sh` - Run only if these contents have not succeeded before, even under another filename.
- `run_onchange_setup.sh` - Run when contents differ from the last successful execution for this filename.
- `run_always.sh` - Run on every full apply.

State is local to each machine. For `.tmpl` scripts, contents are compared after rendering. Changed contents can cause a `run_once_` script to run again.

Scripts normally run among file updates in target-name order. Add `before_` or `after_` after the frequency attribute to run before or after file updates. Target templates are computed before `before_` scripts run, so a script cannot install a password manager needed to render templates in the same invocation.

Example `run_once_before_install-packages.sh.tmpl`:
```gotemplate
{{ if eq .chezmoi.os "darwin" -}}
#!/bin/bash
brew install ripgrep fd bat
{{ else if and (eq .chezmoi.os "linux") (eq (get .chezmoi.osRelease "id") "fedora") -}}
#!/bin/bash
sudo dnf install -y ripgrep fd-find bat
{{ end -}}
```

The `.tmpl` suffix is required to render the conditionals. Unsupported systems render an empty script, which chezmoi skips. See [script behavior](https://www.chezmoi.io/user-guide/use-scripts-to-perform-actions/) and [application order](https://www.chezmoi.io/reference/application-order/).

## Command Reference

See [commands.md](references/commands.md) for selected commands and the [official reference](https://www.chezmoi.io/reference/) for complete documentation.

## Troubleshooting

```bash
chezmoi doctor    # Check configuration
chezmoi verify    # Verify destination matches computed target state
chezmoi diff      # See pending changes
chezmoi status    # File status overview
chezmoi apply --dry-run --verbose  # Show changes without updating destination
```

Preview output may contain plaintext secrets. Dry-run prevents destination changes and script execution, but template functions can still run commands or retrieve secrets. Use `--debug` only in a private session; inspect and redact output before retaining or sharing it.

Clear script execution history only when you intend eligible scripts to run again:
```bash
chezmoi state delete-bucket --bucket=scriptState  # run_once_ history
chezmoi state delete-bucket --bucket=entryState   # run_onchange_ history
```
