# HOMER

HOMER identifies sequence motifs and annotates peaks in genomic data.

HOMER is developed by the [HOMER project](http://homer.ucsd.edu/homer/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `homer` · `5.1-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/homer/5.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/homer) and [GHCR](https://github.com/taffish/homer/pkgs/container/homer).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

HOMER 5.1 defaults to `homer2`. Pass a program name after the launcher to select one of these common tools.

- **Motifs** — `findMotifs.pl`, `findMotifsGenome.pl` and `scanMotifGenomeWide.pl` cover motif discovery and scanning.
- **Tags and peaks** — `makeTagDirectory`, `findPeaks` and `annotatePeaks.pl` handle tag directories, peak calls and annotation.
- **Data** — `homer-data-info` describes the bundled motifs, transcription factor tables and Gene Ontology data. `homer-copy-runtime` creates a persistent copy. `configureHomer.pl` can download separate organism, promoter and genome packages into it.
- **Comparison and annotation** — Additional tools include `findKnownMotifs.pl`, `compareMotifs.pl`, `mergePeaks`, `homerTools` and `GenomeOntology.pl`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install homer 5.1-r1
```

## Data and Databases

<details>
<summary>Data Boundary</summary>

The image includes only the core HOMER software package and the data bundled in
`homer.v5.1.zip`, such as known motifs, known TF tables, GO files, and update
scripts.

Large external HOMER packages are not bundled:

- organism accession packages
- promoter packages
- genome sequence/annotation packages such as `hg38`, `mm10`, `sacCer3`
- project-specific custom genomes, FASTA/GTF files, tag directories, BED files,
  sequencing data, and UCSC resources

Many HOMER workflows can use explicit files directly and do not require a
named HOMER genome package:

```sh
taf-homer findMotifs.pl targets.fa fasta motif-out -fasta background.fa
taf-homer findMotifsGenome.pl peaks.bed genome.fa motif-genome-out -size given
taf-homer annotatePeaks.pl peaks.bed genome.fa > annotated.tsv
```

Named HOMER packages such as `hg38` are different: HOMER records them in
`config.txt` under the HOMER installation root. Because the container image is
immutable and runtime writes are otherwise ephemeral, use a host-visible HOMER
runtime root if you want official packages to persist.

Prepare a personal persistent HOMER root:

```sh
mkdir -p ~/.local/share/taffish/databases/homer
cd ~/.local/share/taffish/databases/homer
taf-homer homer-copy-runtime ./homer-runtime
```

List official packages with that persistent root mounted:

```sh
TAFFISH_DOCKER_RUN_ARGS="-v $PWD/homer-runtime:/opt/homer" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-homer configureHomer.pl -list
```

Install an official package, for example `hg38`:

```sh
TAFFISH_DOCKER_RUN_ARGS="-v $PWD/homer-runtime:/opt/homer" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-homer configureHomer.pl -install hg38
```

Use the installed package:

```sh
TAFFISH_DOCKER_RUN_ARGS="-v $PWD/homer-runtime:/opt/homer" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-homer findMotifsGenome.pl peaks.bed hg38 motif-hg38-out -size given
```

For Podman, use the same mount string in `TAFFISH_PODMAN_RUN_ARGS`. For
Apptainer, bind the directory with `TAFFISH_APPTAINER_RUN_ARGS`, for example
`--bind /path/to/homer-runtime:/opt/homer`.

If rootful Docker creates root-owned files in the persistent runtime directory,
fix ownership on the host after downloads:

```sh
sudo chown -R "$(id -u):$(id -g)" ~/.local/share/taffish/databases/homer
```

The helper:

```sh
taf-homer homer-data-info
taf-homer homer-copy-runtime --help
```

</details>

## Quick Start

Provide the target and background sequences in `targets.fa` and `background.fa`. Choose a new writable `motif-out/` directory.

```sh
taf-homer-v5.1-r1 findMotifs.pl targets.fa fasta motif-out -fasta background.fa
```

Inspect `motif-out/` for the motif discovery results.

## Usage

### What This App Packages

This image contains the HOMER 5.1 core runtime:

- `homer2`: default command and HOMER2 motif analysis executable
- motif workflow scripts such as `findMotifs.pl`, `findMotifsGenome.pl`,
  `findKnownMotifs.pl`, `compareMotifs.pl`, and `scanMotifGenomeWide.pl`
- NGS utilities such as `annotatePeaks.pl`, `makeTagDirectory`, `findPeaks`,
  `makeUCSCfile`, `analyzeRepeats.pl`, `analyzeRNA.pl`, and Hi-C helpers
- compiled C++ helper programs rebuilt from the official source archive for
  the image platform
- bundled HOMER motifs, known transcription-factor tables, GO data, update
  scripts, `COPYING`, and upstream README/configuration material from the
  official software archive
- runtime tools commonly called by HOMER scripts: Perl, `wget`, compression
  utilities, `samtools`, and the compiler/make tools required by
  `configureHomer.pl -check`

The default TAFFISH command is `homer2`:

```sh
taf-homer homer2
taf-homer homer2 find
taf-homer -- find -i sequences.tsv -m motif.motif
```

Use automatic command mode for the rest of the HOMER suite:

```sh
taf-homer findMotifs.pl targets.fa fasta motif-out -fasta background.fa
taf-homer findMotifsGenome.pl peaks.bed genome.fa motif-genome-out -size given
taf-homer annotatePeaks.pl peaks.bed genome.fa > annotated.tsv
taf-homer makeTagDirectory tagdir reads.bed
taf-homer findPeaks tagdir -style factor -o peaks.txt
taf-homer mergePeaks peaks1.txt peaks2.txt > merged.peaks.txt
taf-homer configureHomer.pl -check
```

The `taf-homer -- ...` form passes arguments to the default `homer2` command
when you need the default-command path. For HOMER2 subcommands, the explicit
`taf-homer homer2 ...` command form is usually clearer. For HOMER scripts and
companion binaries, prefer the explicit command form:

```sh
taf-homer findMotifsGenome.pl ...
taf-homer annotatePeaks.pl ...
taf-homer mergePeaks ...
```

### TAFFISH help

```sh
taf-homer-v5.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/homer/5.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

The motif examples use FASTA sequences or BED intervals with a genome FASTA. Motif discovery writes to a directory, while the peak annotation example sends a tabular report to standard output.

## Technical Details

Release: [v5.1-r1](https://github.com/taffish/homer/tree/v5.1-r1) · [Package manifest](https://github.com/taffish/homer/blob/0d692cffaecad38791c0e6f0a0f9cc508a688460/taffish.toml) · Image: `ghcr.io/taffish/homer:5.1-r1`

<details>
<summary>Package overview</summary>

`taf-homer` packages HOMER `5.1`, a command-line suite for motif discovery and
functional genomics analysis across ChIP-seq, motif scanning, peak annotation,
tag directories, RNA-seq/GRO-seq/csRNA-seq utilities, and Hi-C helper workflows.

HOMER is distributed by the Benner Lab / UCSD HOMER website rather than as a
tagged GitHub project. This app uses the official `homer.v5.1.zip` software
archive and compiles the C++ programs inside the container for each declared
Linux platform.

</details>

<details>
<summary>Package Identity</summary>

- name: `homer`
- command: `taf-homer`
- TAFFISH version: `5.1-r1`
- kind: `tool`
- container: `ghcr.io/taffish/homer:5.1-r1`
- native platforms: `linux/amd64`, `linux/arm64`
- upstream: HOMER `5.1`
- upstream source: `http://homer.ucsd.edu/homer/data/software/homer.v5.1.zip`
- upstream source SHA256: `abaa6a1e9a8df902a423fb403dd2d7a85a3cf7706ab4ae099e4a4cfb0e621b12`
- upstream homepage: <http://homer.ucsd.edu/homer/>
- upstream change log: <http://homer.ucsd.edu/homer/changeLog.html>
- upstream license: `GPL-3.0-or-later`

</details>

<details>
<summary>Optional Dependencies and Boundaries</summary>

The image deliberately does not bundle every optional HOMER ecosystem tool.

Not bundled:

- R, DESeq2, edgeR, or other R/Bioconductor packages used by differential
  expression/enrichment helper paths such as advanced normalization or
  `getDiffExpression.pl`
- UCSC `bedGraphToBigWig`, `liftOver`, or BLAT binaries
- legacy `seqlogo`/Ghostscript motif-logo path selected by `-seqlogo`
- large genome/promoter/organism data packages

The default HOMER v5 motif logo path generates SVG logos without the old
`seqlogo`/Ghostscript requirement. BAM-aware paths are supported with packaged
`samtools`. R-heavy statistical workflows should use a dedicated R/Bioconductor
runtime or a future TAFFISH flow that wires HOMER outputs into such a runtime.

HOMER's own updater can download software and data. For TAFFISH reproducibility,
this app does not self-update the packaged HOMER software at runtime; a new
upstream HOMER release should become a new TAFFISH app version. Use
`configureHomer.pl` at runtime only for explicit data-package management in a
persistent mounted runtime root.

</details>

<details>
<summary>Testing</summary>

The smoke test covers:

- fixed source SHA256 and `config.txt` runtime identity for HOMER `5.1`
- Perl module load for bundled HOMER modules
- `homer2`, motif scripts, `annotatePeaks.pl`, and `mergePeaks` usage paths
- helper commands `homer-data-info` and `homer-copy-runtime`
- `samtools` and standard archive/download/compiler utilities
- a tiny offline `mergePeaks` functional path
- a tiny offline `homer2 find` functional path using bundled `chop.motif` and
  an explicit custom FASTA sequence

Smoke tests do not download official genome/promoter/organism packages, do not
run production motif discovery, and do not validate R/DESeq2/edgeR-dependent
paths.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-or-later.

TAFFISH app packaging code and documentation are licensed as Apache-2.0.
The upstream HOMER software is GPL-3.0-or-later. The upstream `COPYING` file is
retained in the image at:

```text
/opt/homer/COPYING
```

If you use HOMER, cite the upstream recommended paper:

Heinz S, Benner C, Spann N, Bertolino E et al. Simple Combinations of
Lineage-Determining Transcription Factors Prime cis-Regulatory Elements
Required for Macrophage and B Cell Identities. Mol Cell. 2010;38(4):576-589.
doi: <https://doi.org/10.1016/j.molcel.2010.05.004>; PMID: 20513432.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
