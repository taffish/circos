# taf-circos

TAFFISH wrapper for [Circos](https://circos.ca/), the classic command-line
engine for publication-quality circular visualization of genomic and relational
data.

This repository packages upstream Circos 0.69-10 as a TAFFISH tool app. It
downloads the official core distribution from circos.ca, installs the required
Perl/GD runtime environment in a Debian 12 container image, and exposes Circos
through the versioned `taf-circos` command.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install circos
```

Install the exact release:

```sh
taf install circos 0.69-10-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Usage

Show TAFFISH app help:

```sh
taf-circos --help
```

Show the app command summary:

```sh
taf-circos
```

Show the TAFFISH package version:

```sh
taf-circos --version
```

Show the upstream Circos version:

```sh
taf-circos circos -v
taf-circos -- --version
```

Inspect the installed Perl module environment and upstream helper scripts:

```sh
taf-circos circos -modules
taf-circos test.modules
taf-circos list.modules
```

Render a Circos plot from a configuration file:

```sh
taf-circos circos -conf circos.conf
```

The app also accepts the common Circos shorthand when the first argument is a
Circos option:

```sh
taf-circos -conf circos.conf
```

Run the bundled GD diagnostic:

```sh
taf-circos gddiag
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the in-container command. For normal Circos usage, naming the upstream command
explicitly is the clearest form:

```sh
taf-circos circos -conf circos.conf -outputdir . -outputfile plot.png
taf-circos circos -modules
taf-circos gddiag
```

Circos configuration files often contain relative paths in `karyotype`,
`<links>`, `<plots>`, and `<<include ...>>` statements. Keep those files under
the current working directory, or use absolute paths that are visible inside
the TAFFISH container. The bundled upstream distribution is installed at:

```text
/opt/circos
```

Common global includes are available at:

```text
/opt/circos/etc/colors_fonts_patterns.conf
/opt/circos/etc/housekeeping.conf
/opt/circos/etc/image.conf
```

## Scope

This app is a focused Circos core environment. It includes the official Circos
core distribution, the main `circos` command, the diagnostic helper commands
`gddiag`, `list.modules`, and `test.modules`, bundled fonts and configuration,
and the Perl/GD modules required by the core plotting engine.

The separate Circos tools and tutorial archives are not bundled. The upstream
core archive contains one example and the core documentation, but standalone
helper tools and tutorial datasets are broader teaching or preprocessing
layers. They can be packaged later as separate TAFFISH tools or flows if they
become a supported Hub target.

The historical `vigsterkr/circos` GitHub repository is useful as an old source
mirror, but its public README and tags correspond to the 0.52 era. This app
therefore uses the official current circos.ca core archive for version 0.69-10
instead of building from that stale mirror.

## Package

```text
name: circos
command: taf-circos
version: 0.69-10-r1
kind: tool
image: ghcr.io/taffish/circos:0.69-10-r1
```

## Container

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the official `circos-0.69-10.tgz` archive from
circos.ca, verifies the pinned SHA256 checksum, installs the archive under
`/opt/circos`, and installs the required Debian Perl/GD runtime modules.

The image includes these user-facing commands:

```text
circos
gddiag
list.modules
test.modules
```

The image also contains `taf-circos-entrypoint` and `taf-circos-smoke` for the
TAFFISH app entry path and smoke validation. They are implementation helpers,
not primary user commands.

The runtime environment includes Perl, GD, SVG support, font parsing support,
the Perl modules checked by `circos -modules`, and Bash, awk, and sort for the
bundled upstream helper scripts.

The upstream download currently requires `curl --insecure` because the
circos.ca HTTPS certificate chain is not accepted by the Debian CA bundle used
during the build. The archive is still pinned by an exact SHA256 checksum:

```text
6ff1014c1682eb2e222ab47a12406759e9a1242bb19a013c595d1f9b645c5b06
```

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

The TAFFISH metadata declares a Docker smoke check:

```text
exist: circos, gddiag, list.modules, test.modules
exist: taf-circos-entrypoint, taf-circos-smoke, perl, bash, awk, sort
test:  app entrypoint prints the Circos command summary
test:  Circos reports upstream version 0.69-10
test:  required Perl modules are available through circos -modules
test:  GD can create a diagnostic PNG
test:  Circos can render a tiny local PNG/SVG plot
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the expected command surface, reports the pinned upstream
version, has the required Perl module environment, and can render a minimal
plot.

## Upstream

- Project: Circos
- Homepage: <https://circos.ca/>
- Download: <https://circos.ca/software/download/circos/>
- Archive: <https://circos.ca/distribution/circos-0.69-10.tgz>
- Historical source mirror: <https://github.com/vigsterkr/circos>
- Upstream license: GPL-3.0
- Primary citation: Krzywinski et al. 2009,
  doi:10.1101/gr.092759.109, PMID:19541911

## Maintainer Notes

Useful checks before publishing:

```sh
taf check
taf compile -- circos -v
taf publish --release --dry-run
docker build -t ghcr.io/taffish/circos:0.69-10-r1 -f docker/Dockerfile .
docker build --platform linux/amd64 -t ghcr.io/taffish/circos:0.69-10-r1-amd64-test -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/circos:0.69-10-r1 circos -v
docker run --rm ghcr.io/taffish/circos:0.69-10-r1 circos -modules
docker run --rm ghcr.io/taffish/circos:0.69-10-r1 taf-circos-smoke
```

The repository wrapper files are licensed under Apache-2.0. Upstream Circos is
distributed under GPL-3.0, and third-party runtime components are distributed
under their own upstream licenses.
