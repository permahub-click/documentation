# Quickstart

[Documentation home](README.md) · [Tiếng Việt](quickstart.vi.md)

## 1. Install the local tools

Use a Bash-compatible environment with Git, Bun, and Rust/Cargo installed. Native Rust dependencies may require your platform's compiler and build tools. The repository currently provides a source installer, not a documented npm global package or prebuilt binary distribution.

```bash
git clone git@github.com:permahub-click/permahub.git
cd permahub
bash scripts/install-local.sh
export PATH="$HOME/.local/bin:$PATH"
permahub --help
command -v git-remote-permahub
```

If GitHub SSH access is not configured, clone with `https://github.com/permahub-click/permahub.git` instead. The installer builds both binaries and installs them into `~/.local/bin`; add that directory to your shell startup configuration to retain it across sessions.

## 2. Create and back up your identity

```bash
permahub init
```

The command prints `ed25519:` followed by 64 lowercase hexadecimal characters. Save this **public owner identity**; it is safe to share. The two private key files are created under `~/.permahub/`. Back them up securely before continuing; see [key safety](identity.md).

## 3. Publish a minimal static site

From a directory where `permahub-demo` does not already exist:

```bash
mkdir permahub-demo
printf '%s\n' '<!doctype html><html lang="en"><meta charset="utf-8"><title>Hello Permahub</title><h1>Hello, Permahub!</h1></html>' > permahub-demo/index.html
permahub deploy ./permahub-demo --project your-unique-site
```

Use your own available, lowercase DNS-safe project name instead of `your-unique-site`. This uploads files, uploads a path manifest, and requests activation of the project's production route. Successful output includes a live HTTPS URL and a `Manifest:` transaction ID. Open the printed URL and keep the ID for later.

Already have a frontend app? Run its static build and deploy the output directory containing `index.html`, for example `permahub deploy ./dist --project your-unique-site`. Permahub does not run your app's build for you.

## 4. Optional: link a readable name

Replace `MANIFEST_TX_ID` with the exact 43-character ID from deployment:

```bash
permahub flashns link your-name.example --manifest MANIFEST_TX_ID --mode permanent
```

The command prints the canonical custom name and a separate **Live HTTPS** URL. Share the printed HTTPS URL; the custom name does not become a publicly registered DNS domain. Omit `--mode permanent` to create a temporary link that expires after 86,400 seconds by default. See [FlashNS](flashns.md).

## 5. Explore your data

Open https://dashboard.permahub.click, paste the full public owner identity from step 2, and select **Explore owner**. Open **Deployments** to see your release or **FlashNS** to see its records. No key is needed to read public data.

Next: [push a Git repository](git.md), [create a deployment preview](deployments.md), or [roll back a release](dashboard.md#roll-back-a-deployment).
