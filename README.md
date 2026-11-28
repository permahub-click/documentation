# Permahub documentation

Permahub combines public Git repositories, static-site deployment, and FlashNS names using a locally controlled Ed25519 identity. Site assets and Git objects are uploaded through ArDrive Turbo; the API and routing layer run on Cloudflare.

## Start here

1. [Quickstart](quickstart.md) — install the tools and publish your first site.
2. [Identity and key safety](identity.md) — back up your identity before publishing.
3. [Git repositories](git.md) — push, clone, fetch, and use branch previews.
4. [Static deployments](deployments.md) — production releases, previews, and rollback.
5. [FlashNS](flashns.md) — readable names, cloud HTTPS aliases, and expiration.
6. [Dashboard](dashboard.md) — explore public data and sign changes in your browser.
7. [CLI reference and troubleshooting](reference.md) — flags, limits, and common errors.
8. [Hướng dẫn nhanh bằng tiếng Việt](quickstart.vi.md).

## Official entry points

- Website: https://permahub.click
- Dashboard: https://dashboard.permahub.click
- API: https://api.permahub.click
- Source: https://github.com/permahub-click/permahub

## Before you upload

**Treat everything you publish as public and permanent.** Do not push private repositories, credentials, personal data, `.env` files, or signing keys. Removing a Git ref, rolling back a site, or letting a name expire does not erase uploaded content. There is no private-repository access-control workflow in the current implementation.

Permanent storage does not mean every named URL is permanent: FlashNS records can expire or be updated, and serving content still depends on the API, gateway, and edge services. Upload availability and free-upload policies depend on ArDrive Turbo; these docs do not promise unlimited free storage or an availability SLA.

## Documentation scope

These guides describe the v1 implementation at source commit `355de88`, including cloud custom-TLD aliases. Examples use illustrative project and domain names; choose a name that is not already owned by someone else. Replace values such as `YOUR_PUBLIC_KEY` and `MANIFEST_TX_ID` before running commands. The guides are based on source behavior, not a claim that every example has been executed against production.

If documentation and your installation disagree, check `permahub --help` and the source revision you built. Report problems through the source repository's Issues tab, with redacted output and tool versions. Never attach private key files.
