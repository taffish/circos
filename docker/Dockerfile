ARG CIRCOS_VERSION=0.69-10
ARG CIRCOS_SHA256=6ff1014c1682eb2e222ab47a12406759e9a1242bb19a013c595d1f9b645c5b06

FROM debian:12-slim AS fetcher

ENV DEBIAN_FRONTEND=noninteractive
ARG CIRCOS_VERSION
ARG CIRCOS_SHA256

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    archive="circos-${CIRCOS_VERSION}.tgz"; \
    url="https://circos.ca/distribution/${archive}"; \
    for attempt in 1 2 3 4 5; do \
      if curl \
          --fail \
          --insecure \
          --location \
          --show-error \
          --continue-at - \
          --connect-timeout 30 \
          --retry 3 \
          --retry-delay 5 \
          --retry-all-errors \
          -o "${archive}" \
          "${url}"; then \
        break; \
      fi; \
      if [ "$attempt" = "5" ]; then exit 1; fi; \
      sleep 10; \
    done; \
    echo "${CIRCOS_SHA256}  ${archive}" | sha256sum -c -; \
    mkdir -p /opt/circos; \
    tar -xzf "${archive}" -C /opt/circos --strip-components=1; \
    rm -f /opt/circos/bin/circos.exe /opt/circos/bin/compile.bat /opt/circos/bin/compile.make; \
    printf '%s\n' \
      '#!/bin/sh' \
      'set -eu' \
      'script_dir="$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)"' \
      'awk '\''!/^[\t ]*use /{next};$2~/^(lib|Circos.*|base|strict|vars|warnings);?$/{next};{sub(";","",$2);print $2}'\'' "$script_dir/circos" "$script_dir/../lib/Circos/"*pm "$script_dir/../lib/Circos.pm" "$script_dir/../lib/Circos/"*/*pm | sort -u' \
      > /opt/circos/bin/list.modules; \
    chmod +x /opt/circos/bin/circos /opt/circos/bin/gddiag /opt/circos/bin/list.modules /opt/circos/bin/test.modules

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive
ARG CIRCOS_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            coreutils \
            libcarp-always-perl \
            libclone-perl \
            libconfig-general-perl \
            libdata-dumper-simple-perl \
            libfile-basedir-perl \
            libfont-ttf-perl \
            libgd-gd2-perl \
            libgetopt-simple-perl \
            libgraphics-colorobject-perl \
            libio-all-perl \
            liblist-allutils-perl \
            liblist-moreutils-perl \
            libmath-bezier-perl \
            libmath-bigint-perl \
            libmath-round-perl \
            libmath-vec-perl \
            libmath-vecstat-perl \
            libparams-validate-perl \
            libreadonly-perl \
            libregexp-common-perl \
            libset-intspan-perl \
            libstatistics-basic-perl \
            libsvg-perl \
            libtext-format-perl \
            mawk \
            perl; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=fetcher /opt/circos /opt/circos
COPY docker/taf-circos-entrypoint /usr/local/bin/taf-circos-entrypoint
COPY docker/taf-circos-smoke /usr/local/bin/taf-circos-smoke

ENV PATH=/opt/circos/bin:${PATH}
ENV PERL5LIB=/opt/circos/lib
ENV LOGNAME=root
ENV USER=root

RUN set -eux; \
    chmod +x /usr/local/bin/taf-circos-entrypoint /usr/local/bin/taf-circos-smoke; \
    taf-circos-entrypoint | grep -F "taf-circos wraps the Circos command-line plotting engine." >/dev/null; \
    taf-circos-entrypoint --version 2>&1 | grep -F "${CIRCOS_VERSION}" >/dev/null; \
    command -v bash >/dev/null; \
    command -v awk >/dev/null; \
    command -v sort >/dev/null; \
    circos -v 2>&1 | grep -F "${CIRCOS_VERSION}" >/dev/null; \
    circos -modules 2>&1 | grep -F "ok" >/dev/null; \
    list.modules 2>&1 | grep -F "Config::General" >/dev/null; \
    test.modules 2>&1 | grep -F "circos -modules" >/dev/null; \
    perl -MList::MoreUtils -e 1; \
    gddiag >/dev/null 2>&1; \
    test -s gddiag.png; \
    rm -f gddiag.png; \
    taf-circos-smoke | grep -F "circos.png" >/dev/null

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=circos
