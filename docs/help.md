taf-circos 0.69-10-r1

TAFFISH wrapper for Circos, the classic command-line engine for circular
visualization of genomic and relational data.

Usage:
  taf-circos [TAF-APP-OPTION]
  taf-circos
  taf-circos [CIRCOS-CMD] [CIRCOS-ARGS...]
  taf-circos [CIRCOS-OPTION] [CIRCOS-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Wrapper-aware calls:
  taf-circos
  taf-circos -- --version
  taf-circos -- --modules

Upstream commands:
  taf-circos circos -conf circos.conf
  taf-circos circos -v
  taf-circos circos -modules
  taf-circos gddiag
  taf-circos list.modules
  taf-circos test.modules

Recommended examples:
  taf-circos --version
  taf-circos circos -v
  taf-circos circos -conf circos.conf
  taf-circos -conf circos.conf
  taf-circos circos -conf circos.conf -outputdir . -outputfile plot.png
  taf-circos circos -modules
  taf-circos gddiag

Bundled core distribution:
  /opt/circos

Common bundled includes:
  /opt/circos/etc/colors_fonts_patterns.conf
  /opt/circos/etc/housekeeping.conf
  /opt/circos/etc/image.conf

Notes:
  - This command runs Circos inside the TAFFISH container image.
  - taf-circos --help and taf-circos --version are handled by the TAFFISH
    command wrapper. Use taf-circos circos -v or taf-circos -- --version for
    the upstream Circos version.
  - Name the upstream command first for normal command-mode usage, such as
    taf-circos circos -conf circos.conf.
  - If the first argument is a Circos option, taf-circos forwards it to the
    upstream circos command, so taf-circos -conf circos.conf also works.
  - Circos configuration files often use relative paths. Keep referenced data
    files under the current working directory, or use absolute paths visible
    inside the container.
  - The image bundles the official Circos core distribution and required Perl
    modules for the core plotting engine, plus Bash, awk, and sort for the
    bundled upstream helper scripts.
  - Separate Circos tools and tutorial archives are not bundled in this app.
  - The historical vigsterkr/circos GitHub repository is an old source mirror;
    this app packages the official circos.ca 0.69-10 distribution.
  - Output PNG/SVG files should be written to the current working directory or
    another mounted user path.

Container:
  image: ghcr.io/taffish/circos:0.69-10-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: Circos
  homepage: https://circos.ca/
  download: https://circos.ca/software/download/circos/
  archive:  https://circos.ca/distribution/circos-0.69-10.tgz
  citation: Krzywinski et al. 2009, doi:10.1101/gr.092759.109
