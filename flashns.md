# FlashNS

[Documentation home](README.md) · [Quickstart](quickstart.md)

FlashNS associates an owner-controlled name with a content manifest. The canonical FlashNS name may use a custom suffix that is **not registered in public DNS**. Each record also has a Cloudflare HTTPS alias intended to work in an ordinary browser; the CLI and dashboard print that live HTTPS URL.

## Link a manifest from the CLI

First obtain a 43-character `Manifest:` ID from `permahub deploy`. Then run:

```bash
permahub flashns link myapp.bernie --manifest MANIFEST_TX_ID --mode permanent
```

The name must use DNS-safe ASCII labels of 1–63 characters (total up to 253 characters). If you provide a single label, Permahub appends `.permahub.click`. Common mappings are:

- `myapp.permahub` → `myapp.permahub.click`
- `myapp.bernie` → `myapp--bernie.permahub.click`
- `myapp.example.org` → `myapp--example-org.permahub.click`

The full custom FQDN is canonical; its alias is a transport-friendly HTTPS address. Use the `Live HTTPS` value printed by the CLI or shown in the dashboard when sharing a normal web link. Names and aliases are unique: conflicting registrations fail rather than taking another owner's active name.

## Permanent or ephemeral

```bash
permahub flashns link preview.permahub --manifest MANIFEST_TX_ID --mode ephemeral --ttl 3600
```

`ephemeral` records expire after the requested TTL (60–31,536,000 seconds); the default is 86,400 seconds. An expired record is no longer listed as active and a request to its recognized route returns HTTP 410. Create a new record with a fresh TTL when you want to renew a preview.

`permanent` records do not expire. The CLI accepts the same TTL option for syntax validation, but a permanent record has no expiration cutoff. A production deployment on `main` is also permanent; a non-main deployment's automatic branch-preview record expires after 24 hours.

## Browser dashboard

1. Open the dashboard over HTTPS.
2. Enter your `ed25519:…` owner identity and select **Explore owner**.
3. Open **FlashNS** to inspect records without loading a key.
4. To link or update a record, load the matching `key.json`, enter the domain, manifest ID, mode, and TTL, then select **Sign & link domain**.
5. Copy the HTTPS URL shown with the record. Select **Forget signing key** or close the page when done.

If the owner identity in the form does not match the loaded key, the dashboard rejects the write. A private key is not necessary for public browsing.

## What expiration means

Expiration stops the record from serving through FlashNS; it does **not** delete immutable uploaded content or its manifest. Switching a name to another manifest likewise changes routing, not the availability of older objects. Do not publish information on the assumption that a temporary name makes the content private or temporary.

## Resolver (optional, local development)

The CLI includes a DNS/HTTP resolver for local testing:

```bash
permahub resolver --http-port 8080 --dns-port 5353
```

It binds HTTP to `127.0.0.1` and `::1`, and DNS over UDP/TCP to `127.0.0.1`; default ports are 8080 and 5353. It is an optional development tool, not required by visitors and not a public DNS registration. Run `permahub resolver --help` for supported flags. Stop it with Ctrl-C.

Some DNS clients only use port 53, and this resolver deliberately binds loopback rather than a public interface. Follow your OS resolver documentation if you need to direct local test traffic to a non-default port. Do not expose the local resolver to an untrusted network.
