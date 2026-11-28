# Identity and key safety

[Documentation home](README.md)

## Your public identity and private keys

Run `permahub init` after installing the tools. It creates:

| File | Purpose | Share it? |
| --- | --- | --- |
| `~/.permahub/key.json` | Signs API writes: Git refs, deployments, and FlashNS changes | No |
| `~/.permahub/upload-key.json` | Signs uploaded data items | No |
| Printed `ed25519:…` owner | Identifies your repositories and records | Yes |

The two keys serve different roles. Only select `key.json` when the dashboard requests a signing key; never select `upload-key.json`.

Re-running `permahub init` reuses valid existing keys and creates missing files. It does not intentionally rotate your identity. If it reports invalid keys or permissions, investigate rather than deleting the files and starting again.

## Back up before publishing

Keep an encrypted backup of both files in a trusted location separate from this computer. A trusted password manager or encrypted offline backup is preferable to a plaintext copy in cloud storage. Test restoration in a safe environment without overwriting your working keys.

There is no account password, password-reset workflow, or implemented ownership-transfer/key-rotation command. Losing the identity key can prevent future changes to the records owned by that identity. Generating a new key creates a different owner, not access to the old one.

On POSIX systems, the directory is created with mode `0700` and files with mode `0600`. After securely restoring files, repair permissions if necessary:

```bash
chmod 700 ~/.permahub
chmod 600 ~/.permahub/key.json ~/.permahub/upload-key.json
```

Do not use symlinks for the key directory or key files. Do not print private key contents into logs or support tickets.

## Browser signing

The dashboard reads an explicitly selected identity file into page memory and signs requests locally. The current code does not persist the loaded key in browser storage or send it as an API field. This is not a hardware-wallet boundary: the page's JavaScript can access the selected key while loaded.

Only load a key on a dashboard you trust, over HTTPS, on a trusted machine. Public browsing needs no private key. Use **Forget signing key** or close the page when done. Reloading the page also clears the in-memory key.

## Permanent publication checklist

Before deploying a directory or pushing Git history:

- Review every file and the complete Git history for secrets, personal data, and proprietary content.
- Keep `.permahub`, `.env`, tokens, database dumps, and private keys out of the upload directory and Git history.
- Remember that `.gitignore` does not exclude files from `permahub deploy`: the CLI scans every regular file beneath the selected directory.
- A later commit deleting a secret does not remove earlier uploaded objects. Rotate any exposed credential immediately.
- Expiring a FlashNS name or rolling back only changes routing, not stored content.
