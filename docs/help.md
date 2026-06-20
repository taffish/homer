homer 5.1-r1

Usage:
  taf-homer homer2 [HOMER2-ARGS...]
  taf-homer -- [OPTION-LEADING-HOMER2-ARGS...]
  taf-homer findMotifs.pl [ARGS...]
  taf-homer findMotifsGenome.pl [ARGS...]
  taf-homer annotatePeaks.pl [ARGS...]
  taf-homer makeTagDirectory [ARGS...]
  taf-homer findPeaks [ARGS...]
  taf-homer mergePeaks [ARGS...]

Purpose:
  HOMER 5.1 command-line suite for motif discovery and functional genomics
  analysis. The default command is homer2; other HOMER programs are available
  through TAFFISH automatic command mode.

Wrapper options:
  taf-homer --help       Show this TAFFISH help.
  taf-homer --version    Show TAFFISH wrapper version.
  taf-homer --compile    Compile the wrapper.
  taf-homer -- [ARGS...] Pass option-leading arguments to the default homer2.

Upstream help:
  taf-homer homer2
  taf-homer homer2 find
  taf-homer findMotifs.pl
  taf-homer findMotifsGenome.pl
  taf-homer annotatePeaks.pl
  taf-homer mergePeaks
  taf-homer configureHomer.pl -check

Common workflows:
  taf-homer homer2 find -i sequences.fa -m motif.motif > motif-sites.tsv
  taf-homer findMotifs.pl targets.fa fasta motif-out -fasta background.fa
  taf-homer findMotifsGenome.pl peaks.bed genome.fa motif-genome-out -size given
  taf-homer annotatePeaks.pl peaks.bed genome.fa > annotated.tsv
  taf-homer makeTagDirectory tagdir reads.bed
  taf-homer findPeaks tagdir -style factor -o peaks.txt
  taf-homer mergePeaks peaks1.txt peaks2.txt > merged.peaks.txt

Packaged commands:
  homer2                    HOMER2 motif analysis executable; default command.
  findMotifs.pl             Motif discovery from gene lists or FASTA files.
  findMotifsGenome.pl       Motif discovery from genomic regions.
  annotatePeaks.pl          Peak/region annotation and tag counting.
  makeTagDirectory          Build HOMER tag directories from reads.
  findPeaks                 Peak calling from tag directories.
  scanMotifGenomeWide.pl    Motif scanning against named or custom genomes.
  configureHomer.pl         Official HOMER package/data configuration helper.
  homer-data-info           TAFFISH summary of data-package boundaries.
  homer-copy-runtime        Copy /opt/homer to a persistent host-visible root.

Data and package boundary:
  The image includes core HOMER software plus bundled motifs, known TF tables,
  GO data, update scripts, and config for HOMER 5.1.

  Large external organism, promoter, and genome packages are not bundled.
  Many commands can use explicit files directly, for example genome.fa or GTF.
  Named HOMER packages such as hg38 require config.txt entries under /opt/homer.

Prepare persistent official HOMER packages:
  mkdir -p ~/.local/share/taffish/databases/homer
  cd ~/.local/share/taffish/databases/homer
  taf-homer homer-copy-runtime ./homer-runtime

  TAFFISH_DOCKER_RUN_ARGS="-v $PWD/homer-runtime:/opt/homer" \
    TAFFISH_CONTAINER_BACKEND=docker \
    taf-homer configureHomer.pl -list

  TAFFISH_DOCKER_RUN_ARGS="-v $PWD/homer-runtime:/opt/homer" \
    TAFFISH_CONTAINER_BACKEND=docker \
    taf-homer configureHomer.pl -install hg38

  TAFFISH_DOCKER_RUN_ARGS="-v $PWD/homer-runtime:/opt/homer" \
    TAFFISH_CONTAINER_BACKEND=docker \
    taf-homer findMotifsGenome.pl peaks.bed hg38 motif-out -size given

Notes:
  Use TAFFISH_PODMAN_RUN_ARGS for Podman with the same -v mount. For Apptainer,
  use TAFFISH_APPTAINER_RUN_ARGS with --bind /path/to/homer-runtime:/opt/homer.
  Runtime package downloads need network access and enough host disk space.
  Rootful Docker may create root-owned files in mounted data directories.

Boundaries:
  Not bundled: R/DESeq2/edgeR, UCSC bedGraphToBigWig/liftOver, BLAT,
  legacy seqlogo/Ghostscript paths, large HOMER genome/promoter/organism data.
  The packaged smoke tests are offline tiny checks, not production validation.

Detailed documentation:
  Upstream homepage: http://homer.ucsd.edu/homer/
  Upstream program index: http://homer.ucsd.edu/homer/introduction/programs.html
  TAFFISH app repository: https://github.com/taffish/homer
