# Dashboard

[Documentation home](README.md) · [Open dashboard](https://dashboard.permahub.click)

The dashboard offers a read-only view of public data and a browser-based signing flow for supported changes. Explore owner data without a key; only load a key when you intend to write.

## Explore a public owner

1. Open https://dashboard.permahub.click.
2. Enter the complete `ed25519:` owner identity printed by `permahub init`.
3. Select **Explore owner**.
4. Choose a repository to view refs, recent commits, and files; use the deployment and FlashNS tabs for releases and names.

An owner with no records shows an empty state. The dashboard reads public API data; it does not grant private-repository access. Loading a key belonging to a different owner does not grant access to that identity's records.

## Load a key to make changes

Select **Load signing key**, then choose `~/.permahub/key.json`. The dashboard checks its format and that the private and public key match. The key remains in page memory while loaded; it is cleared when the page closes or you choose **Forget signing key**. Do not choose `upload-key.json`.

The dashboard currently supports FlashNS record creation/update and deployment rollback. It does not provide file upload, Git push, repository creation, deletion of stored content, or key recovery. Use the local CLI for Git and deploy workflows.

## Roll back a deployment

1. Enter your owner identity and explore it.
2. Select **Deployments** and locate the project and branch.
3. Load the matching identity key.
4. Choose **Signed rollback** beside the release you want to activate.
5. Confirm the active release and test its printed project URL.

Rollback signs a request that points the deployment branch back to an earlier manifest. It does not remove later releases or uploaded assets. A `main` deployment's production URL remains permanent unless its active content is changed.

## Use the dashboard safely

- Confirm the HTTPS host is exactly `dashboard.permahub.click` before selecting a key file.
- Browse with no key whenever possible; load one only for the write you need.
- Do not use a shared or untrusted device for key signing.
- A browser key load is not a hardware signer and does not protect the key from compromised page JavaScript.
- Never share screenshots or console output that contain private key data.
- If the service is unavailable, wait and retry; do not repeatedly submit a signed operation without checking whether it succeeded.
