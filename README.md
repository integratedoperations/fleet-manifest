# Fleet manifest

The signed statement of which image builds self-updating appliances should run.

| Channel | Files |
|---|---|
| `dev` | `dev/fleet-manifest.json`, `dev/fleet-manifest.json.sig` |
| `stable` | `stable/fleet-manifest.json`, `stable/fleet-manifest.json.sig` |

Each manifest lists image digests, a serial, an issue and expiry time, a ring
ceiling and a halt flag. It holds no credential and no information about any
individual appliance.

## Trust

Nothing in this repository is trusted because it is here. An appliance accepts
a manifest only when its detached signature (ECDSA P-384, SHA-384) verifies
against a public key the appliance was built with, the serial is higher than
the last one it accepted, and the manifest has not expired. The signing keys
are not in this repository.

To check a manifest yourself, with the channel's public key:

```sh
{ printf %s 'io.integratedops.fleet-manifest.v1'; cat dev/fleet-manifest.json; } |
  openssl dgst -sha384 -verify fleet-dev.pub.pem -signature dev/fleet-manifest.json.sig
```

Files here are written by a release process. Do not edit them by hand: an
edited manifest no longer matches its signature and every appliance refuses it.
