# Bowtie 2

Bowtie 2 aligns single-end or paired-end reads to an indexed reference genome and writes SAM alignments.

Bowtie 2 is developed by the [Bowtie 2 project](https://bowtie-bio.sourceforge.net/bowtie2/index.shtml). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `bowtie2` · `2.5.5-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/bowtie2/2.5.5-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/bowtie2) and [GHCR](https://github.com/taffish/bowtie2/pkgs/container/bowtie2).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Bowtie 2 version 2.5.5 provides three main commands. The launcher shows help without arguments.

- `bowtie2` handles alignment options and writes SAM output.
- `bowtie2-build` creates indexes from reference FASTA files.
- `bowtie2-inspect` reports index details or recovers reference sequences.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install bowtie2 2.5.5-r1
```

## Quick Start

Place `reference.fa` in a writable directory with no existing `reference_index` files.

```sh
taf-bowtie2-v2.5.5-r1 bowtie2-build reference.fa reference_index
```

Look for the Bowtie 2 index files with the `reference_index` prefix in that directory.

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

### TAFFISH help

```sh
taf-bowtie2-v2.5.5-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/bowtie2/2.5.5-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

The alignment examples refer to the index by its shared filename prefix and write SAM files. Input reads may be single-end or paired-end. Bowtie 2 also accepts gzip- or bzip2-compressed FASTQ and FASTA.

## Technical Details

Release: [v2.5.5-r1](https://github.com/taffish/bowtie2/tree/v2.5.5-r1) · [Package manifest](https://github.com/taffish/bowtie2/blob/aed37dd5e60ff98695167d6c53baf972cbb5c92d/taffish.toml) · Image: `ghcr.io/taffish/bowtie2:2.5.5-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Bowtie 2](https://bowtie-bio.sourceforge.net/bowtie2/index.shtml),
a fast and memory-efficient aligner for sequencing reads against long reference
genomes.

This repository packages upstream Bowtie 2 2.5.5 as a TAFFISH tool app. It
uses the official upstream Linux release archive for each target architecture
and exposes `bowtie2`, `bowtie2-build`, and `bowtie2-inspect` through a
portable Debian 12 container image.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install bowtie2
```

Install the exact release:

```sh
taf install bowtie2 2.5.5-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: bowtie2
command: taf-bowtie2
version: 2.5.5-r1
kind: tool
image: ghcr.io/taffish/bowtie2:2.5.5-r1
```

</details>

<details>
<summary>Container</summary>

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

</details>

<details>
<summary>Maintainer Notes</summary>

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

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-or-later.

### Upstream

- Project: Bowtie 2
- Homepage: <https://bowtie-bio.sourceforge.net/bowtie2/index.shtml>
- Source: <https://github.com/BenLangmead/bowtie2>
- Releases: <https://github.com/BenLangmead/bowtie2/releases>
- Downloads: <https://github.com/BenLangmead/bowtie2/releases/tag/v2.5.5>
- SourceForge mirror: <https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.5.5/>
- Upstream license: GPL-3.0-or-later
- Citation: Langmead and Salzberg 2012, doi:10.1038/nmeth.1923, PMID:22388286

### Packaging and third-party terms

The repository wrapper files are licensed under Apache-2.0. Upstream Bowtie 2
is distributed under the GPL-3.0-or-later license, and third-party runtime
components are distributed under their own upstream licenses.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
