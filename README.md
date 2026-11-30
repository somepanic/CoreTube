# CoreTube

CoreTube is a YouTube TV app based on TizenTube, built as a Kodi add-on for CoreELEC boxes with Amlogic chips. It makes one add-on zip for each kind of CoreELEC:

| Box | CoreELEC | `--arch` |
|---|---|---|
| 32-bit, for example a Fire TV Cube (2nd gen) | 21, Amlogic-ng | `arm` |
| 64-bit, for example a Xiaomi stick | 22, Amlogic-no | `aarch64` |

## Install

CoreTube is published in the [somepanic Kodi repository](https://github.com/somepanic/somepanic.github.io). To install through Kodi and receive updates, add `https://somepanic.github.io/` as a source in **Settings > File manager > Add source**. Open **Add-ons > Install from zip file**, choose that source, and install the repository ZIP. Enable **Unknown sources** in Kodi's add-on settings if prompted. Then choose **Install from repository > somepanic > Video add-ons > CoreTube**. Kodi selects the matching package for CoreELEC 21 (ARM) or 22 (AArch64); use only these supported systems.

If you already installed CoreTube from a ZIP, open its add-on information, choose **Versions**, and select CoreTube from **somepanic** to receive repository updates.

## Tests

```sh
./build-coretube.sh test --docker
```

Without `--docker`, the tests need Python 3.10 or newer with pytest (`python3 -m pip install -r requirements-dev.txt`). GitHub Actions runs them on every pull request.

## Repository updates

The [somepanic Kodi repository](https://github.com/somepanic/somepanic.github.io) publishes CoreTube's latest stable GitHub release: it checks for a new one every 6 hours. Upload both architecture ZIPs (`browser.tizentube-<version>-arm.zip` and `browser.tizentube-<version>-aarch64.zip`) and `SHA256SUMS` before publishing each release. The repository checks both checksums, and that each launcher is built for its architecture. To publish a release at once, run **Publish the Kodi repository** in that repository's Actions.

## Build Prerequisites

A Linux PC (x86-64) with Docker.

A lot of disk space: the Cobalt source is about 25 GB, and a CoreELEC build folder is tens of GB.

Two folders the build can reuse or fill:

- a CoreELEC build folder (--build-dir). A new one may belong to root: the build then creates CoreELEC's folder inside it for the build user (uid 1000). A folder CoreELEC has already built in must not belong to root;
- a Cobalt folder (--cobalt-dir) for the Cobalt source and its tools.

A first build into empty folders will take several hours. Later builds reuse what is already built. Create the folders first if they do not exist yet.

## Build

```sh
./build-coretube.sh --docker --arch arm \
  --build-dir /path/to/coreelec-build --cobalt-dir /path/to/cobalt
```

Use `--arch aarch64` for the 64-bit add-on, with its own build folder. The zip lands in `out/arm/` or `out/aarch64/`, named `browser.tizentube-<version>.zip`.

The build runs five steps in order: `sources`, `packages`, `cobalt`, `helper` and `zip`. Run one of them with `--only STEP`. See every option with `./build-coretube.sh --help`.

The CoreELEC build folder may already hold other CoreELEC work. CoreTube adds its own `coretube-*` packages and reuses the rest. It keeps its CoreELEC source copy in a `coretube-coreelec` folder inside CoreELEC's own `build.CoreELEC-…` folder, and runs as the owner of that folder. If a package in the folder was built from different sources, the build stops and lists it instead of replacing it. Do not run another CoreELEC build in the same folder at the same time.

## License

CoreTube's own files are under the BSD-3-Clause license (`LICENSE`). Some files keep the license they came with, shown at their top.
