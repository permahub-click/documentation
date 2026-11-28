# CLI reference and troubleshooting

[Documentation home](README.md) · [Quickstart](quickstart.md)

## Commands

```text
permahub init
permahub deploy <dist-dir> --project <name> [--branch <branch>]
permahub flashns link <domain-or-subdomain> --manifest <tx-id> [--mode ephemeral|permanent] [--ttl <seconds>]
permahub resolver [--http-port <port>] [--dns-port <port>]
```

Run `permahub --help` for the installed binary's built-in usage. All operations use `https://api.permahub.click` by default. `PERMAHUB_API_URL` is an advanced override intended for development or testing, not a normal user setting.

| Option | Default | Notes |
| --- | --- | --- |
| `--project <name>` | required for deploy | Lowercase DNS-safe name; 1–63 characters. |
| `--branch <branch>` | `main` | Nonempty, up to 128 characters; preview names are sanitized. |
| `--manifest <id>` | required for FlashNS | 43-character Arweave transaction ID. |
| `--mode <mode>` | `ephemeral` | `permanent` does not expire; `ephemeral` uses TTL. |
| `--ttl <seconds>` | `86400` | Integer from 60 through 31,536,000. |
| `--http-port <port>` | `8080` | Resolver loopback HTTP port, 1–65535. |
| `--dns-port <port>` | `5353` | Resolver loopback UDP/TCP port, 1–65535. |

## Common errors

### `command not found: permahub` or `git-remote-permahub`

The installer places binaries in `~/.local/bin`. Run `export PATH="$HOME/.local/bin:$PATH"` and verify with `command -v permahub` and `command -v git-remote-permahub`. Restart your shell after adding this directory to its startup file.

### `Key permissions must be 0600`

On POSIX, use `chmod 600 ~/.permahub/key.json ~/.permahub/upload-key.json`. Keep the containing directory private (`chmod 700 ~/.permahub`) and do not loosen permissions to work around the check.

### `Deploy requires a directory and a DNS-safe --project name`

Provide an existing directory and a valid lowercase project name, for example `permahub deploy ./dist --project my-site`. The name cannot start/end with a hyphen.

### `Deployment requires index.html`

Run the frontend's build command first and pass the generated static output directory. Do not pass the source directory of a framework app unless it is already a usable static site.

### `Symlinks are not deployable`

The deploy scanner deliberately rejects symbolic links. Create real files in a clean output directory and retry.

### `Path manifest exceeds 95,000 bytes`

The manifest describing paths is too large, often due to many files or long names. Reduce the number/length of deployed paths. Individual asset chunking does not reduce manifest size.

### `Invalid or expired authentication envelope`, `Nonce has already been used`, or `Signing key does not match`

Confirm the owner and key match, your system clock is accurate, and the request has not already been submitted. A signed write includes a short-lived timestamp and a one-use nonce. If the first request may have succeeded, inspect the dashboard before retrying.

### `Domain belongs to another owner`, reserved domain, or cloud alias conflict

Choose a different available name. Do not assume an expired name or alias is immediately reusable; check active owner records and retry later if the conflict persists.

### Rate limit or upload/network error

The CLI retries HTTP 429 upload responses a limited number of times. Check connectivity and upstream status; avoid launching overlapping deployments. A partially uploaded attempt may have stored objects even if final registration failed.

### Git says `unsupported`, or Git cannot find the transport helper

Ensure `git-remote-permahub` is installed and on `PATH`, then check `command -v git-remote-permahub`. `permahub://` is the custom-helper transport, not a built-in Git URL scheme.

### The live page is stale, missing assets, or a preview expired

Inspect the active release and URL in the dashboard. Test that build output contains the expected files and root `index.html`, and check paths are case-sensitive. Re-deploy after fixing the output. Expired previews require a new deployment or FlashNS record.

## Verify installation

```bash
permahub --help
command -v permahub
git-remote-permahub
```

The Git helper is normally invoked by Git using its remote-helper protocol; running it without a protocol request may print an error or usage output. For the supported workflow, configure a `permahub://` remote and run Git commands from inside a repository.
