# Chezmoi Command Reference

Selected commands for chezmoi v2.73.0. See the [official reference](https://www.chezmoi.io/reference/) and `chezmoi <command> --help` for full options.

## Core Commands

| Command | Description |
|---------|-------------|
| `chezmoi init` | Initialize source directory and optionally clone dotfiles repo |
| `chezmoi init <repo>` | Clone repo and initialize (e.g., `chezmoi init github-username`) |
| `chezmoi apply` | Update destination files to match computed target state |
| `chezmoi add <file>` | Add file to source directory |
| `chezmoi update` | Pull latest changes and apply |
| `chezmoi diff` | Compare computed target state with destination state |
| `chezmoi status` | Show status of managed files |
| `chezmoi push` | Stage, commit, and push all source changes (v2.73.0+) |

## Adding Files

```bash
chezmoi add ~/.bashrc              # Add file
chezmoi add --template ~/.bashrc   # Add as template
chezmoi add --encrypt ~/.ssh/id_rsa  # Add encrypted
chezmoi add -r ~/.config/nvim      # Add directory recursively
chezmoi add --follow ~/.config/link  # Follow symlinks
```

Directories are recursive by default. `add` on an already-managed target replaces its source with destination contents; use `chattr +template` to convert an existing source file without replacing it. Secret-detection warnings are not a guarantee that a file is safe to commit. See [add](https://www.chezmoi.io/reference/commands/add/).

## Editing

```bash
chezmoi edit ~/.bashrc           # Edit source only
chezmoi edit --apply ~/.bashrc   # Apply this target after editor exits
chezmoi edit --watch ~/.bashrc   # Apply edited targets when saved
chezmoi edit-config          # Edit chezmoi config
chezmoi cd                   # Open shell in source directory
```

Without targets, `edit` opens the source working tree and `--apply` is ignored. `--watch` requires targets and working hard links; it watches the edited files, not included templates or other dependencies. See [edit](https://www.chezmoi.io/reference/commands/edit/).

Capture edits made directly to destination files:

```bash
chezmoi re-add ~/.bashrc         # Capture changed non-template files
chezmoi merge ~/.gitconfig       # Reconcile destination, source, and target
```

`re-add` preserves encryption attributes but does not overwrite templates. For templates, edit the source or use `merge` with a configured merge tool (`vimdiff` by default), then inspect `diff`. See [re-add](https://www.chezmoi.io/reference/commands/re-add/) and [merge](https://www.chezmoi.io/reference/commands/merge/).

## Viewing & Comparing

```bash
chezmoi cat ~/.bashrc        # Show computed target contents, not raw source
chezmoi diff                 # Diff all managed files
chezmoi diff ~/.bashrc       # Diff specific file
chezmoi status               # Show which files differ
chezmoi data                 # Show template data
chezmoi managed              # List managed files
chezmoi unmanaged            # List unmanaged files in home
chezmoi ignored              # List targets excluded by .chezmoiignore
```

`cat` and `diff` render templates and decrypt encrypted files; they can retrieve and display plaintext secrets. `data` can expose sensitive config values. Preview commands are not a sandbox for untrusted template functions. See [cat](https://www.chezmoi.io/reference/commands/cat/) and [diff](https://www.chezmoi.io/reference/commands/diff/).

## File Attributes

Change file attributes with `chezmoi chattr`:

```bash
chezmoi chattr +template ~/.bashrc   # Convert to template
chezmoi chattr +encrypted ~/.secret  # Mark as encrypted
chezmoi chattr +private ~/.ssh       # Remove group/world permissions
chezmoi chattr +executable ~/.local/bin/script  # Mark executable
```

Attribute prefixes in source directory:
- `dot_` - Dot file (e.g., `dot_bashrc` -> `.bashrc`)
- `private_` - Remove group/world permissions (normally 0600 for files, 0700 for directories; executable files retain owner execute permission)
- `executable_` - Executable file
- `encrypted_` - Encrypted file
- `symlink_` - Symlink
- `create_` - Create if not exists, don't update
- `modify_` - Modify existing file with script
- `run_` - Run script
- `once_` - With `run_`, run only if the contents have not succeeded before
- `onchange_` - With `run_`, run when contents differ from the last successful execution for that filename
- `before_` / `after_` - With `run_`, run before/after file updates
- `empty_` - Keep an empty file; without it, empty rendered files are removed

Prefixes have a prescribed order and vary by target type. See [source-state attributes](https://www.chezmoi.io/reference/source-state-attributes/) for the full list.

## Scripts

Create scripts manually in the source directory; use `.tmpl` when their contents contain template actions.

| Example source name | Behavior |
|---------------------|----------|
| `run_setup.sh` | Run on every full apply |
| `run_once_setup.sh` | Run if this content hash has not succeeded before, even under another filename |
| `run_onchange_setup.sh` | Run if contents differ from the last successful execution for this filename |
| `run_once_before_setup.sh.tmpl` | Render, then run before file updates if that content hash is new |
| `run_onchange_after_setup.sh.tmpl` | Render, then run after file updates if contents changed |

History is local to each machine. Hashes use rendered contents for templates; changing contents can rerun a `run_once_` script. All scripts must be idempotent. Normal scripts run among file updates in target-name order. Target state is computed before `before_` scripts execute, so they cannot provide dependencies needed to render the target state in that invocation.

Scripts need a shebang but do not need an executable bit in source state. An empty rendered script is skipped. Dry-run does not execute scripts, but rendering can still run commands and retrieve secrets. See [scripts](https://www.chezmoi.io/user-guide/use-scripts-to-perform-actions/) and [application order](https://www.chezmoi.io/reference/application-order/).

## Git Operations

```bash
chezmoi git status           # Run git in source directory
chezmoi git add .
chezmoi git -- commit -m "msg"
chezmoi git push
```

Git flags must follow `--` to avoid being interpreted by chezmoi. For example, review remote changes before applying:

```bash
chezmoi git -- pull --autostash --rebase
chezmoi diff
chezmoi apply
```

On v2.73.0 or later:

```bash
chezmoi push                  # Stage all source changes, commit, and push
```

`push` uses Git's configured remote and tracking branch, generating a commit message by default. It neither captures destination-only edits nor applies files. Review source changes for plaintext secrets before any commit or push; use explicit Git operations for selective staging. See [git](https://www.chezmoi.io/reference/commands/git/), [push](https://www.chezmoi.io/reference/commands/push/), and [daily operations](https://www.chezmoi.io/user-guide/daily-operations/).

## State Management

```bash
chezmoi state dump           # Dump state database
chezmoi state delete-bucket --bucket=scriptState  # Clear run_once_ history
chezmoi state delete-bucket --bucket=entryState   # Clear run_onchange_ history
chezmoi state reset          # Reset all persistent state
chezmoi forget ~/.bashrc     # Stop managing; keep destination file
```

Clearing script history makes eligible scripts run again on a later apply; confirm they are safe to rerun. To deliberately delete a target from both source and destination:

```bash
chezmoi destroy ~/.bashrc    # Permanently delete this target in both locations
```

`destroy` requires targets and deletes files permanently; back up both source and destination first. Prefer `forget` to stop management without deleting the destination. `purge` removes chezmoi's configuration and data, not all managed destination files. See [destroy](https://www.chezmoi.io/reference/commands/destroy/), [forget](https://www.chezmoi.io/reference/commands/forget/), and [state](https://www.chezmoi.io/reference/commands/state/).

## Encryption

```bash
chezmoi age-keygen -o ~/.config/chezmoi/key.txt  # Generate private age identity
chezmoi encrypt ~/.secret    # Write ciphertext to stdout; does not add target
chezmoi decrypt encrypted.age  # Write plaintext to stdout
```

Create the config directory before key generation. Configure `encryption = "age"`, `[age].identity`, and `[age].recipient` as shown in the main skill before adding encrypted files. Never commit the private identity or plaintext decryption output; back up the identity securely. See [age setup](https://www.chezmoi.io/user-guide/encryption/age/).

## Machine Setup

For a trusted, reviewed repository:
```bash
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply github-username
```

To inspect changes before applying, use `chezmoi init github-username`, then `chezmoi diff` and `chezmoi apply`. Initialization and rendering may execute commands, so review untrusted repository source before initializing. See [daily operations](https://www.chezmoi.io/user-guide/daily-operations/).

## Doctor & Debugging

```bash
chezmoi doctor               # Check system configuration
chezmoi verify               # Verify destination matches computed target state
chezmoi execute-template '{{ .chezmoi.os }}'  # Test template
chezmoi apply --dry-run --verbose  # Preview without updating destination
```

Dry-run prevents destination changes and script execution, not template command execution or secret retrieval. Verbose output, `diff`, `cat`, and `execute-template` can display plaintext secrets. Use `--debug` only in a private session: logs may include secret output, session tokens, and command arguments. Redact before retaining or sharing output and use non-secret fixtures for shareable diagnostics. See [global flags](https://www.chezmoi.io/reference/command-line-flags/global/).
