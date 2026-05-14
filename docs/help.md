taf-bowtie2 2.5.5-r1

TAFFISH wrapper for Bowtie 2, a fast and memory-efficient aligner for
sequencing reads against long reference genomes.

Usage:
  taf-bowtie2 [TAF-APP-OPTION]
  taf-bowtie2
  taf-bowtie2 [BOWTIE2-ARGS...]
  taf-bowtie2 bowtie2 [BOWTIE2-ARGS...]
  taf-bowtie2 bowtie2-build [BUILD-ARGS...] <REFERENCE> <INDEX_PREFIX>
  taf-bowtie2 bowtie2-inspect [INSPECT-ARGS...] <INDEX_PREFIX>
  taf-bowtie2 <COMMAND> [COMMAND-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-bowtie2 bowtie2 --help
  taf-bowtie2 bowtie2 --version
  taf-bowtie2 bowtie2-build --help
  taf-bowtie2 bowtie2-build --version
  taf-bowtie2 bowtie2-inspect --help
  taf-bowtie2 bowtie2-inspect --version

Recommended examples:
  taf-bowtie2 bowtie2-build reference.fa reference_index
  taf-bowtie2 -x reference_index -U reads.fq -S aligned.sam
  taf-bowtie2 -x reference_index -1 reads_R1.fq -2 reads_R2.fq -S paired.sam
  taf-bowtie2 --very-sensitive -x reference_index -U reads.fq -S sensitive.sam
  taf-bowtie2 bowtie2-inspect --summary reference_index
  taf-bowtie2 bowtie2-inspect -n reference_index

Common Bowtie 2 commands:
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

Notes:
  - This command runs Bowtie 2 inside the TAFFISH container image.
  - Options passed directly to "taf-bowtie2" are treated as "bowtie2" options,
    so ordinary alignment can be written as "taf-bowtie2 -x INDEX -U reads.fq".
  - Use explicit command mode for "bowtie2-build" and "bowtie2-inspect".
  - Use "bowtie2-build" to build a Bowtie 2 index before alignment.
  - Use "bowtie2-inspect" to inspect, summarize, or extract sequences from an
    existing Bowtie 2 index.
  - FASTQ/FASTA read inputs compressed as .gz or .bz2 are supported by the
    upstream Bowtie 2 wrapper.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.
  - This image packages upstream Bowtie 2 2.5.5 in a Debian 12 runtime image
    using the official upstream Linux release archives.

Container:
  image: ghcr.io/taffish/bowtie2:2.5.5-r1
  supported backends: apptainer, podman, docker

Upstream:
  project: Bowtie 2
  homepage: https://bowtie-bio.sourceforge.net/bowtie2/index.shtml
  source:   https://github.com/BenLangmead/bowtie2
  downloads: https://github.com/BenLangmead/bowtie2/releases/tag/v2.5.5
