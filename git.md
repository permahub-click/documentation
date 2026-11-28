# Git repositories

[Documentation home](README.md) · [Install tools](quickstart.md)

## Push an existing repository

Install both `permahub` and `git-remote-permahub`, put `~/.local/bin` on `PATH`, and run `permahub init`. In your local Git repository:

```bash
git status
git remote add permahub permahub://ed25519:YOUR_PUBLIC_KEY/my-repo
git push permahub main
```

Replace `YOUR_PUBLIC_KEY` with the 64-character public key printed by initialization, without duplicating the `ed25519:` prefix. Replace `my-repo` with a lowercase DNS-safe repository name of 1–63 characters. Use your actual branch name if it is not `main`.

The first successful push registers the repository; there is no separate create-repository CLI command. The signing identity must match the owner in the remote URL. Your normal Git commit author and email are separate from this API signing identity.

If a `permahub` remote already exists, inspect `git remote -v` before changing it. Adding Permahub does not require removing your existing GitHub remote.

## Clone and fetch

On a machine with the transport helper installed:

```bash
git clone permahub://ed25519:YOUR_PUBLIC_KEY/my-repo
git -C my-repo fetch origin
git -C my-repo log --oneline --all
```

Use the repository owner's public key when cloning someone else's repository. Public reads do not require their private key. A clone normally names its remote `origin`, whereas the push example above adds a remote named `permahub`.

## Branches and tags

```bash
git push permahub feature-demo
git push permahub --tags
```

The helper transfers reachable Git objects and updates branch/tag refs. Normal Git conflict and fast-forward rules still matter: fetch and inspect competing changes instead of forcing an update to bypass a conflict. Uploaded objects remain stored even if their refs change.

The transport is a custom Git remote helper, not a GitHub-compatible HTTP or SSH Git endpoint. A machine without `git-remote-permahub` cannot directly clone a `permahub://` URL. Do not assume Git LFS, private repositories, issues, pull requests, or CI runners are provided.

## Git branch previews versus deployments

A push of a non-`main` branch can create a 24-hour FlashNS record using a sanitized `<branch>-<repo>` name, provided the name is valid and not owned by someone else. This preview serves files directly from the Git branch; the repository must contain the intended static files and an `index.html` for the site's entry point.

**A Git push does not run a frontend build.** Pushing a source tree containing only framework source files will not produce a working built site. Use [static deployments](deployments.md) to upload build output. Pushing `main` alone does not create the production deployment route created by `permahub deploy`.

## Browse the result

Open the dashboard, explore the public owner identity, and select the repository under **Bucket Explorer**. You can select a branch or tag, browse directories, view text files, and inspect commit history. Binary files are shown as a size notice, not rendered as text. Submodule entries are not navigable.
