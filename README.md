# woodhouse-os releases

Signed OS updates for woodhouse-os, the appliance OS for Raspberry Pi 4
and 5 that runs Woodhouse. Devices fetch from here on their own. Nothing in
this repo needs to be installed by hand.

## Layout

| Path | Contents |
| --- | --- |
| Releases | One release per version, with a RAUC bundle per board: `woodhouse-os-<board>-<version>.raucb` |
| `channels/<channel>/<board>.json` | Channel manifest: the newest bundle for that channel and board |
| `channels/<channel>/<board>.json.sig` | Detached manifest signature (base64) |
| `keys/` | Public keys devices verify with |

Channels are `stable` (versions `YYYY.MM.N`) and `beta`
(`YYYY.MM.N-beta.N`, marked as pre-releases).

## Manifest

```json
{
  "channel": "stable",
  "board": "rpi4",
  "version": "2026.12.0",
  "issued": "2026-12-10T00:00:00Z",
  "url": "https://github.com/woodhouseio/woodhouse-os-releases/releases/download/2026.12.0/woodhouse-os-rpi4-2026.12.0.raucb",
  "sha256": "...",
  "size": 123456789
}
```

## How a device updates

Once a day, with random jitter, a device fetches the manifest for its
channel and board. The request carries no device or user identifiers. It
installs only if all of these hold:

1. The manifest signature verifies against `keys/manifest.pub`
   (ML-DSA-65, FIPS 204, context string `woodhouse-os manifest v1`).
2. The manifest names the device's channel and board, and was issued no
   earlier than the last manifest the device accepted.
3. The version is newer than the running one, and has not failed to boot
   on that device before.
4. The downloaded bundle matches the manifest's size and SHA-256.
5. RAUC verifies the bundle's own signature against
   `keys/release-keyring.pem` (ECDSA P-384) before writing it.

The bundle goes to the inactive A/B slot. The device reboots into it during
the night, and keeps it only if the system comes up healthy. Otherwise it
falls back to the previous slot.

## Verifying by hand

The bundle signature, with [RAUC](https://rauc.io):

The certificate is for code signing, which RAUC only accepts with
`check-purpose=codesign-rauc` (a system config, as on the device):

```sh
cat > verify.conf <<EOF
[system]
compatible=woodhouse-os-rpi4
bootloader=noop
[keyring]
path=keys/release-keyring.pem
check-purpose=codesign-rauc
EOF
rauc info --conf=verify.conf woodhouse-os-rpi4-<version>.raucb
```

The bundle against its manifest:

```sh
sha256sum woodhouse-os-rpi4-<version>.raucb
grep sha256 channels/stable/rpi4.json
```
