# Chezmoi Password Manager Integration

Chezmoi integrates with password managers via template functions. Secret retrieval happens whenever a relevant template is rendered, including `apply`, `diff`, `cat`, and `execute-template`; it is not limited to writing files. Source templates can contain references instead of secrets, but generated destination files still contain plaintext secrets.

This is selected guidance, not an exhaustive integration reference. See the official [password manager index](https://www.chezmoi.io/user-guide/password-managers/) for supported managers and setup instructions. Authenticate the relevant CLI before rendering templates.

## 1Password

```toml
# ~/.config/chezmoi/chezmoi.toml
[onepassword]
  command = "op"
  mode = "account"  # Default mode
  prompt = false   # Authenticate before use; suitable for unattended commands
```

In `account` mode, use an authenticated CLI session. Already signed-in CLI desktop integration with biometric authentication does not require a manual `op signin`. Set `mode = "service"` explicitly for service accounts with `OP_SERVICE_ACCOUNT_TOKEN`, or `mode = "connect"` for Connect with `OP_CONNECT_HOST` and `OP_CONNECT_TOKEN`; provision these credentials outside the source repository. Connect does not support `onepasswordDocument`.

Do not enable `prompt = true` on shared machines: verified or acquired session tokens can be passed to `op` as command-line arguments visible to other users. Keep `prompt = false` for unattended use. See the official [mode configuration and sign-in prompt warning](https://www.chezmoi.io/user-guide/password-managers/1password/#sign-in-prompt).

Template functions:
```
{{ onepassword "item-name" }}                    # Structured item, not a scalar secret
{{ onepasswordRead "op://vault/item/field" }}    # Read specific field
{{ onepasswordDocument "document-name" }}        # Get document
```

If a shell configuration must export a token, store this as `private_dot_zshrc.tmpl` in the source state:
```
export GITHUB_TOKEN={{ onepasswordRead "op://Personal/github-token/password" | shellQuote }}
```

[`shellQuote`](https://www.chezmoi.io/reference/templates/functions/shellQuote/) protects POSIX-shell substitutions from apostrophes and shell expansion; do not add literal quotes around the template expression. In v2.73.0 it doubles literal backslashes, so this assignment is suitable only for values without backslashes. Use application-supported runtime retrieval for affected secrets rather than rendering a shell assignment or substituting raw quotes. Prefer runtime retrieval over exporting secrets globally in shell startup.

## Bitwarden

```toml
[bitwarden]
  command = "bw"
```

```
{{ bitwarden "item" "id-or-name" }}
{{ bitwardenFields "item" "id-or-name" }}
{{ bitwardenAttachment "filename" "item-id" }}
```

## Bitwarden Secrets Manager

```toml
[bitwardenSecrets]
  command = "bws"
```

```
{{ (bitwardenSecrets "secret-id").value }}
```

[`bitwardenSecrets`](https://www.chezmoi.io/reference/templates/bitwarden-functions/bitwardenSecrets/) returns structured JSON; select `.value` for the secret itself. Authenticate `bws` before use rather than embedding an access token in the template.

## LastPass

```
{{ lastpass "item-name" }}
{{ lastpassRaw "item-name" }}
```

## pass (Password Store)

```
{{ pass "path/to/secret" }}
{{ passRaw "path/to/secret" }}
```

## Vault (HashiCorp)

```
{{ vault "secret/data/path" }}
```

## gopass

```
{{ gopass "path/to/secret" }}
{{ gopassRaw "path/to/secret" }}
```

## KeePassXC

```toml
[keepassxc]
  database = "/path/to/database.kdbx"
```

```
{{ (keepassxc "entry-name").Password }}
{{ keepassxcAttribute "entry-name" "attribute" }}
```

[`keepassxc`](https://www.chezmoi.io/reference/templates/keepassxc-functions/keepassxc/) returns a structure; select `.Password` for the password or `.UserName` for the username.

## AWS Secrets Manager

```
{{ awsSecretsManager "secret-name" }}
```

## Azure Key Vault

```
{{ azureKeyVault "secret-name" "vault-name" }}
```

[`azureKeyVault`](https://www.chezmoi.io/reference/templates/azure-key-vault-functions/azureKeyVault/) takes the secret name first; the vault name is optional. It returns the latest version, not a selected historical version.

## Doppler

```
{{ doppler "secret-name" "project" "config" }}
{{ dopplerProjectJson "project" "config" }}
```

[`doppler`](https://www.chezmoi.io/reference/templates/doppler-functions/doppler/) takes the secret name first, followed by optional project and config arguments.

## Keychain (macOS)

```
{{ keyring "service" "user" }}
```

## Secret Command (Generic)

Run any command to get secrets:
```toml
[secret]
  command = "my-secret-tool"
```

```
{{ secret "arg1" "arg2" }}
{{ (secretJSON "arg1" "arg2").password }}
```

[`secretJSON`](https://www.chezmoi.io/reference/templates/secret-functions/secretJSON/) parses structured JSON. The example assumes the command returns an object with a `password` field; select the field that matches your command's actual output.

## Secrets need protection outside the source template

1. Template functions do not replace preexisting literal secrets in source files. Inspect the source and staged changes before every Git commit or push. Secret scanners can help, but do not detect every secret.
2. Mark destination configurations containing secrets `private_`, for example `private_dot_zshrc.tmpl`. This removes group and world permission bits; it does not encrypt the destination file or protect it from the owner or privileged users.
3. Treat rendered `diff`, `cat`, and `execute-template` output, and other diagnostic output, as plaintext secret material. Avoid logging it or placing it in shared terminals, recordings, or issue reports.
4. `--debug` can expose secret-command stdout, session tokens, and command arguments. Diagnose in a private session, and redact sensitive output before retaining or sharing it. Use nonsecret fixtures when checking template logic instead of invoking a real manager.
5. Some integrations cache repeated lookups during a single chezmoi invocation. This is not universal caching or a durable secrets store; a later invocation may retrieve the secret again.
6. Authenticate before use. Keep interactive prompts disabled for unattended commands, and never enable 1Password prompting on shared machines.
