# Developer notes

Paths and commands below are from the repository root. Back to the [README](../README.md).

## Repository layout

| Path | |
|---|---|
| `apps/jap_moonride`, `test/app` | the app (Node 8, on the head unit), built with the kit, and its tests |
| `kit/` | the app kit (build script and runtime) |
| `daemon/` | `moonlightd.js`, the service's control plane (Node 22): pairing, launch, the relay |
| `native/mgu-moonlight` | the streaming binary (C++): moonlight-common-c, MSDK decoder, audio, USB pads |
| `tools/jap-moonride` | the service's tool: manifest, unit, build script (`jap-node22` and `jap-wireproxy` are in mgu-apps) |
| `release/` | makes the Store release (`catalog.json` and the artifacts) |

## Building

You need Docker (on a Mac: colima; set `TMPDIR` to a folder outside `/var/folders`), Python 3, Node.js, and a
checkout of the [MGU Store](https://github.com/robertnisipeanu/mgu-store) for its packer (`MGU_STORE=<path>`).
BMW's oap-sdk is never part of this repository or of a release. To build or test the app you need your own copy,
extracted from your head unit with `kit/tools/extract_sdk.js`, in `./oap-sdk`.

```sh
python3 kit/tools/build.py jap_moonride               # the app: dist/jap_moonride@<version>.tgz
make -C native/mgu-moonlight target                   # the streaming binary (x86_64, glibc 2.27)
sh tools/jap-moonride/build.sh                        # the tool artifact, in dist/
sh release/release.sh                                 # dist/release/: catalog.json + artifacts (no oap-sdk)
```

Tests:

```sh
# the app against a fake service and renderer, on Node 8 (the head unit's)
docker run --rm --network none -v "$PWD:/w" -w /w node:8.16.0-alpine \
  sh -c 'mkdir -p /tmp/t && node test/app/smoke.js /w/dist/jap_moonride /tmp/t'
docker run --rm -v "$PWD:/w" -w /w node:8.16.0-alpine node test/app/screentouch.js
# the service's PNG reader and relay, on Node 22 (relay_test needs 127.0.0.2-4: Linux)
docker run --rm --network none -v "$PWD:/w" -w /w/daemon node:22-alpine \
  sh -c 'node test/png.js && node test/relay_test.js'
```

## Releasing

Make a GitHub release named `catalog` (tag `catalog`) and upload every file of `dist/release/`: `catalog.json`,
the two `.tgz` artifacts and `jap_moonride.png`. The Store reads `catalog.json` from that release and checks
every download against its size and sha256. For a new version, run `release/release.sh` again and replace the
release's files.

