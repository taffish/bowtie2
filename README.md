# taf-bowtie2

TAFFISH wrapper for [Bowtie 2](https://bowtie-bio.sourceforge.net/bowtie2/index.shtml),
a fast and memory-efficient aligner for sequencing reads against long reference
genomes.

This repository packages upstream Bowtie 2 2.5.5 as a TAFFISH tool app. It
uses the official upstream Linux release archive for each target architecture
and exposes `bowtie2`, `bowtie2-build`, and `bowtie2-inspect` through a
portable Debian 12 container image.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install bowtie2
```

Install the exact release:

```sh
taf install bowtie2 2.5.5-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Usage

Show TAFFISH app help:

```sh
taf-bowtie2 --help
```

Show the in-container Bowtie 2 command summary:

```sh
taf-bowtie2
```

Show upstream Bowtie 2 help and version:

```sh
taf-bowtie2 bowtie2 --help
taf-bowtie2 bowtie2 --version
taf-bowtie2 bowtie2-build --help
taf-bowtie2 bowtie2-inspect --help
```

Build an index and align single-end reads:

```sh
taf-bowtie2 bowtie2-build reference.fa reference_index
taf-bowtie2 -x reference_index -U reads.fq -S aligned.sam
```

Align paired-end reads:

```sh
taf-bowtie2 -x reference_index -1 reads_R1.fq -2 reads_R2.fq -S paired.sam
```

Inspect an index:

```sh
taf-bowtie2 bowtie2-inspect --summary reference_index
taf-bowtie2 bowtie2-inspect -n reference_index
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
treated as a command available inside the container image. The default wrapper
keeps ordinary Bowtie 2 alignment concise:

```sh
taf-bowtie2 -x reference_index -U reads.fq -S aligned.sam
```

Explicit command mode is also supported and is preferred for build and inspect
operations:

```sh
taf-bowtie2 bowtie2 -x reference_index -U reads.fq -S aligned.sam
taf-bowtie2 bowtie2-build reference.fa reference_index
taf-bowtie2 bowtie2-inspect --summary reference_index
```

When an upstream option conflicts with a TAFFISH wrapper option, name the
upstream command explicitly:

```sh
taf-bowtie2 bowtie2 --help
taf-bowtie2 bowtie2 --version
```

## Package

```text
name: bowtie2
command: taf-bowtie2
version: 2.5.5-r1
kind: tool
image: ghcr.io/taffish/bowtie2:2.5.5-r1
```

## Container

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the official Bowtie 2 2.5.5 Linux release archive
from the GitHub release for the target architecture, and installs the upstream
command suite into `/usr/local/bin`.

The image includes:

```text
bowtie2
bowtie2-build
bowtie2-inspect
bowtie2-align-s
bowtie2-align-l
bowtie2-align-s-debug
bowtie2-align-l-debug
bowtie2-build-s
bowtie2-build-l
bowtie2-build-s-debug
bowtie2-build-l-debug
bowtie2-inspect-s
bowtie2-inspect-l
bowtie2-inspect-s-debug
bowtie2-inspect-l-debug
taf-bowtie2-entrypoint
```

Runtime dependencies include Perl and Python 3 for the upstream wrapper
scripts, plus the shared libraries used by the official Linux binaries,
including zlib, bzip2, xz/lzma, zstd, and the standard GCC/C++ runtime. The
image also includes the `gzip` and `bzip2` helper commands used by Bowtie 2
for compressed read input and compressed unaligned/aligned read output paths.

The TAFFISH metadata declares a Docker smoke check:

```text
exist: bowtie2, bowtie2-build, bowtie2-inspect
exist: bowtie2-align-s, bowtie2-align-l, bowtie2-align-s-debug
exist: bowtie2-align-l-debug, bowtie2-build-s, bowtie2-build-l
exist: bowtie2-build-s-debug, bowtie2-build-l-debug
exist: bowtie2-inspect-s, bowtie2-inspect-l
exist: bowtie2-inspect-s-debug, bowtie2-inspect-l-debug
exist: taf-bowtie2-entrypoint, perl, python3, gzip, bzip2
test:  taf-bowtie2-entrypoint displays the command-suite summary
test:  bowtie2, bowtie2-build, and bowtie2-inspect report version 2.5.5
test:  representative Bowtie 2 help paths are available
test:  gzip and bzip2 helpers are available for compressed read inputs
test:  build a tiny local index with bowtie2-build
test:  align tiny gzip-compressed and bzip2-compressed FASTQ reads with bowtie2
test:  inspect the tiny index with bowtie2-inspect
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the Bowtie 2 command suite, that the reported upstream version is
strictly 2.5.5, and that a minimal local index/build/align/inspect workflow
actually runs.

## Upstream

- Project: Bowtie 2
- Homepage: <https://bowtie-bio.sourceforge.net/bowtie2/index.shtml>
- Source: <https://github.com/BenLangmead/bowtie2>
- Releases: <https://github.com/BenLangmead/bowtie2/releases>
- Downloads: <https://github.com/BenLangmead/bowtie2/releases/tag/v2.5.5>
- SourceForge mirror: <https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.5.5/>
- Upstream license: GPL-3.0-or-later
- Citation: Langmead and Salzberg 2012, doi:10.1038/nmeth.1923, PMID:22388286

## Maintainer Notes

Useful checks before publishing:

```sh
taf check
taf compile -- bowtie2 --version
taf compile -- bowtie2-build --help
taf publish --release --dry-run
docker build --check -f docker/Dockerfile .
docker build -t ghcr.io/taffish/bowtie2:2.5.5-r1 -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/bowtie2:2.5.5-r1 taf-bowtie2-entrypoint --version
docker run --rm ghcr.io/taffish/bowtie2:2.5.5-r1 bowtie2-build --help
```

The repository wrapper files are licensed under Apache-2.0. Upstream Bowtie 2
is distributed under the GPL-3.0-or-later license, and third-party runtime
components are distributed under their own upstream licenses.
