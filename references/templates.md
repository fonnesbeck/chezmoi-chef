# Chezmoi Templating Guide

Chezmoi uses Go's `text/template` syntax with Sprig extensions. This guide covers selected patterns; see the [official templating guide](https://www.chezmoi.io/user-guide/templating/) for more.

## Creating Templates

```bash
chezmoi add --template ~/.bashrc       # Add as template
chezmoi chattr +template ~/.bashrc     # Convert existing to template
chezmoi edit ~/.bashrc                 # Edit the source template
```

Template files have a `.tmpl` suffix in the source directory. For example, `dot_bashrc.tmpl` renders to `~/.bashrc`; source attributes and the suffix are not part of the target name. An empty rendered file is removed unless its source name has the `empty_` attribute, for example `empty_dot_bashrc.tmpl`.

## Basic Syntax

```
{{ .chezmoi.hostname }}              # Variable
{{ if eq .chezmoi.os "linux" }}      # Conditional
{{ range .items }}                   # Loop
{{- .variable -}}                    # Trim whitespace
{{/* comment */}}                    # Comment
```

Trim markers (`{{-` and `-}}`, with adjacent whitespace) remove whitespace including newlines. Use them carefully to avoid joining configuration lines.

## Built-in Variables

Inspect available data with `chezmoi data`. It can contain secrets; do not share plaintext output or rendered diagnostics.

### .chezmoi namespace

| Variable | Description |
|----------|-------------|
| `.chezmoi.arch` | Architecture (amd64, arm64) |
| `.chezmoi.fqdnHostname` | Fully qualified hostname |
| `.chezmoi.gid` | Group ID |
| `.chezmoi.group` | Group name |
| `.chezmoi.homeDir` | Home directory path |
| `.chezmoi.hostname` | Short hostname |
| `.chezmoi.kernel` | Linux-only metadata object from `/proc/sys/kernel` |
| `.chezmoi.os` | OS (linux, darwin, windows) |
| `.chezmoi.osRelease` | OS release info (Linux) |
| `.chezmoi.sourceDir` | Chezmoi source directory |
| `.chezmoi.uid` | User ID |
| `.chezmoi.username` | Username |

### Linux metadata

Guard Linux-only objects before accessing them. OS-release keys retain their case: `idLike` and `versionID` are valid but optional. `get` returns an empty string for a missing key; `hasKey` distinguishes missing from present.

```gotemplate
{{ if eq .chezmoi.os "linux" }}
kernel={{ .chezmoi.kernel.ostype }} {{ .chezmoi.kernel.osrelease }}
distribution={{ get .chezmoi.osRelease "id" }}
family={{ get .chezmoi.osRelease "idLike" }}
{{ if hasKey .chezmoi.osRelease "versionID" }}
version={{ get .chezmoi.osRelease "versionID" }}
{{ end }}
{{ end }}
```

See the [variable reference](https://www.chezmoi.io/reference/templates/variables/).

## Custom Variables

### In config file

```toml
# ~/.config/chezmoi/chezmoi.toml
[data]
  email = "user@example.com"
  name = "User Name"

[data.work]
  email = "user@company.com"
```

Access: `{{ .email }}`, `{{ .work.email }}`

### In data files

```yaml
# ~/.local/share/chezmoi/.chezmoidata.yaml
editor: nvim
git:
  email: user@example.com
```

These `.chezmoidata.*` files are static structured data, not templates. They merge into the root data dictionary in lexical filesystem order; later values override earlier ones. Dictionaries merge, while other values, including lists, are replaced. Config `[data]` takes precedence over these files. Neither `.chezmoidata.*` nor `.chezmoidata/` data is available during configuration initialization. See [static data files](https://www.chezmoi.io/reference/special-files/chezmoidata-format/).

## Conditionals

```
{{ if eq .chezmoi.os "darwin" }}
# macOS config
{{ else if eq .chezmoi.os "linux" }}
# Linux config
{{ end }}

{{ if eq .chezmoi.os "linux" }}
{{ if eq (get .chezmoi.osRelease "id") "fedora" }}
# Fedora-specific
{{ end }}
{{ end }}

{{ if or (eq .chezmoi.hostname "work") (eq .chezmoi.hostname "office") }}
# Work machines
{{ end }}

{{ if not .personal }}
# Not personal machine
{{ end }}
```

## Comparison Operators

| Function | Description |
|----------|-------------|
| `eq` | Equal |
| `ne` | Not equal |
| `lt` | Less than |
| `le` | Less than or equal |
| `gt` | Greater than |
| `ge` | Greater than or equal |

## Useful Functions

### String functions (Sprig)

```
{{ .name | lower }}                  # Lowercase
{{ .name | upper }}                  # Uppercase
{{ .name | title }}                  # Title Case
{{ .name | trim }}                   # Trim whitespace
{{ .name | replace "old" "new" }}    # Replace
{{ .name | quote }}                  # Add quotes
```

`quote` produces a quoted string; it is not shell escaping. For values substituted into a POSIX shell command, use `shellQuote`:

```gotemplate
export EMAIL={{ .email | shellQuote }}
```

Version caveat: v2.73.0's `shellQuote` doubles literal backslashes. The example is suitable for values without backslashes; for affected secrets, use application-supported runtime retrieval rather than a generated shell assignment. Do not substitute raw quotes as a workaround.

### Chezmoi functions

```
{{ include "file.txt" }}             # Literal source-relative contents
{{ stat "/path/to/file" }}           # File stat info
{{ glob "*.txt" }}                   # Glob files
{{ lookPath "nvim" }}                # Find executable
{{ output "cmd" "arg" }}             # Run command, get output
{{ joinPath .chezmoi.homeDir ".config" }}  # Join paths
```

### Configuration initialization prompts

Prompt functions, including `promptChoice`, are available during initialization, not ordinary dotfile rendering. Put this in source-root `.chezmoi.toml.tmpl`:

```gotemplate
{{ $email := promptStringOnce . "email" "Enter email" -}}
[data]
email = {{ $email | quote }}
```

`chezmoi init` renders this template and writes the configuration. On later initialization, `promptStringOnce` reuses an existing string value from config data. Persistence comes from writing `[data]`, not from the prompt function caching its result. Ordinary dotfile templates then use `{{ .email }}`.

To preview the initialization template, enable init functions explicitly:

```bash
chezmoi execute-template --init < "$(chezmoi source-path)/.chezmoi.toml.tmpl"
```

This previews output; it does not persist configuration. See [configuration initialization](https://www.chezmoi.io/reference/special-files/chezmoi-format-tmpl/) and [init functions](https://www.chezmoi.io/reference/templates/init-functions/).

## Reusable Templates

Create in `.chezmoitemplates/`:

```
# .chezmoitemplates/git-config.tmpl
[user]
  name = {{ .name }}
  email = {{ .email }}
```

Use the Go `template` action and pass data explicitly; without `.` the included template receives nil data:

```gotemplate
{{ template "git-config.tmpl" . }}
```

[`include`](https://www.chezmoi.io/reference/templates/functions/include/) reads literal file contents, with relative paths based on the source directory. It does not render template actions in that file. [`includeTemplate`](https://www.chezmoi.io/reference/templates/functions/includeTemplate/) renders a file with supplied data, searching `.chezmoitemplates` first and then the source directory:

```gotemplate
{{ include "notes.txt" }}
{{ includeTemplate "git-config.tmpl" . }}
```

Templates in `.chezmoitemplates` are unavailable during configuration initialization.

## Testing Templates

```bash
chezmoi execute-template '{{ .chezmoi.hostname }}'
chezmoi execute-template < ~/.local/share/chezmoi/dot_bashrc.tmpl
chezmoi diff  # See what would change
chezmoi cat ~/.bashrc  # See rendered output
```

Rendering is not a general sandbox. Command functions such as `output` and password-manager functions can run commands or fetch secrets during rendering, `diff`, and `--dry-run`. Inspect unfamiliar templates before previewing them, and do not share plaintext rendered secrets or diagnostics.

## Common Patterns

### OS-specific blocks

```
{{ if eq .chezmoi.os "darwin" -}}
export HOMEBREW_PREFIX="/opt/homebrew"
{{- else if eq .chezmoi.os "linux" -}}
export HOMEBREW_PREFIX="/home/linuxbrew/.linuxbrew"
{{- end }}
```

### Machine-specific config

```
{{ if eq .chezmoi.hostname "laptop" -}}
export DISPLAY_SCALE=2
{{- end }}
```

To leave a managed file untouched on other machines, put this in source-root `.chezmoiignore`:

```gotemplate
{{ if ne .chezmoi.hostname "laptop" }}
.config/laptop.conf
{{ end }}
```

The pattern is a destination-relative target name, not `dot_config/laptop.conf.tmpl`. `.chezmoiignore` is always rendered as a template, even without a `.tmpl` suffix. Inspect the effective ignored paths with `chezmoi ignored`. See [ignore patterns](https://www.chezmoi.io/reference/special-files/chezmoiignore/).

### Optional includes

```
{{ if stat (joinPath .chezmoi.homeDir ".config/local.sh") -}}
source ~/.config/local.sh
{{- end }}
```

`stat` reads the current filesystem, not chezmoi's future target state. This condition does not predict whether another managed file will be created or removed by the same apply.
