FROM debian:12-slim AS fetcher

ARG TARGETARCH
ARG BOWTIE2_VERSION=2.5.5
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      unzip \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/bowtie2

RUN set -eux; \
    detected_arch="${TARGETARCH:-$(dpkg --print-architecture)}"; \
    case "${detected_arch}" in \
        amd64) bowtie2_arch="x86_64" ;; \
        arm64) bowtie2_arch="aarch64" ;; \
        *) echo "Unsupported target architecture: ${detected_arch}" >&2; exit 1 ;; \
    esac; \
    archive="bowtie2-${BOWTIE2_VERSION}-linux-${bowtie2_arch}.zip"; \
    curl --retry 5 --retry-all-errors --connect-timeout 30 -fsSL -o "${archive}" \
        "https://github.com/BenLangmead/bowtie2/releases/download/v${BOWTIE2_VERSION}/${archive}"; \
    unzip -q "${archive}"; \
    install -m 0755 "bowtie2-${BOWTIE2_VERSION}-linux-${bowtie2_arch}"/bowtie2* /usr/local/bin/

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bzip2 \
      gzip \
      libbz2-1.0 \
      libgcc-s1 \
      liblzma5 \
      libstdc++6 \
      libzstd1 \
      perl \
      python3 \
      zlib1g \
 && rm -rf /var/lib/apt/lists/*

COPY --from=fetcher /usr/local/bin/bowtie2* /usr/local/bin/
COPY docker/taf-bowtie2-entrypoint /usr/local/bin/taf-bowtie2-entrypoint
RUN chmod +x /usr/local/bin/taf-bowtie2-entrypoint

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=bowtie2
