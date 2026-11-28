# Static deployments

[Documentation home](README.md) · [Quickstart](quickstart.md)

Permahub publishes **already-built static files**. Build your app locally first; deploy a directory containing `index.html`.

```bash
permahub deploy ./dist --project my-site
```

The project name must be 1–63 lowercase DNS-safe characters, may contain hyphens, and must not start or end with a hyphen. Choose a name that is available and not reserved. Permahub does not overwrite another owner's domain.

## Production deployment

A deployment on branch `main` activates the production route `https://<project>.permahub.click` with no expiration. Check the CLI output for the actual URL and manifest transaction ID. Opening the domain may briefly encounter caching or service delays; retry and check the dashboard before repeating uploads.

The CLI uploads every regular file beneath the directory you specify, including hidden files. It does not follow symbolic links; a symlink or unsupported filesystem entry fails the deployment. Review the directory before uploading:

```bash
find ./dist -type f -print
```

`.gitignore` does not affect this upload scan. Keep credentials, source maps containing sensitive data, and unrelated files out of `dist`.

## Branch previews

Use `--branch` for a named preview:

```bash
permahub deploy ./dist --project my-site --branch feature-demo
```

The route is derived by sanitizing `<branch>-<project>`, so this example prints the preview URL based on `feature-demo-my-site`. Preview deployment records expire after 86,400 seconds. Changing the branch string can change the preview name; sanitized names can collide. Inspect the printed URL and dashboard record rather than assuming it matches your branch verbatim.

## Roll back

Open the dashboard and load the owner's public identity. In **Deployments**, find the older release under the project and branch and choose **Signed rollback**. The dashboard signs the rollback with the loaded `key.json` and reactivates the selected manifest. This changes the active pointer; it does not erase the release or its uploaded assets.

## Asset and storage limits

- Each file can be chunked for upload, but a single deployed content item is limited to 64 MiB by the storage reader.
- A 95,000-byte direct-upload threshold determines whether Permahub chunks an asset; this is **not** a 95 KB maximum file size.
- A path manifest must fit within 95,000 bytes. Sites with very many files or long paths can exceed it even when each asset is small.
- Requests that are too large, missing `index.html`, invalid paths, or corrupt uploads fail rather than creating a valid site.
- Content is uploaded through ArDrive Turbo. Confirm its current availability and terms independently; Permahub source code does not establish a free-storage guarantee or SLA.

## Missing files and paths

The static host looks up requested files in the manifest and falls back to the manifest's index file when a path is absent. This is useful for some single-page applications, but it is not a promise of framework-specific routing behavior. Test deep links and asset paths after deployment.
