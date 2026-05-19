# quartet

TAFFISH wrapper for [quarTeT](https://github.com/aaranyue/quarTeT), a
telomere-to-telomere toolkit for genome assembly finishing and chromosome
feature analysis.

This app packages upstream quarTeT `v1.2.5` as `quartet 1.2.5-r1`. The default
TAFFISH command runs a small `quartet` launcher for the upstream
`python3 /opt/quartet/quartet.py` CLI. Command mode remains enabled, so the same
container can also run `quartet.py`, module scripts, and bundled helper tools
such as `minimap2`, `nucmer`, `tidk`, `blastn`, and `Rscript`.

Package metadata:

```text
name: quartet
command: taf-quartet
version: 1.2.5-r1
kind: tool
image: ghcr.io/taffish/quartet:1.2.5-r1
upstream release: v1.2.5
upstream runtime version: version 1.2.5 in the quartet help banner
```

## Quick Start

Show the TAFFISH package version:

```sh
taf-quartet --version
```

Show upstream quarTeT help. Because `--help` belongs to the TAFFISH wrapper, use
`--` or command mode to reach upstream help:

```sh
taf-quartet -- --help
taf-quartet quartet --help
taf-quartet quartet AssemblyMapper -h
```

Run the four upstream modules:

```sh
taf-quartet AssemblyMapper -r reference.fa -q phased_contigs.fa -p sample -t 8 --noplot
taf-quartet GapFiller -d draft.fa -g ultra_long_contigs.fa -p sample -t 8 --noplot
taf-quartet TeloExplorer -i genome.fa -c plant -p sample
taf-quartet CentroMiner -i genome.fa --TE te.gff3 --gene genes.gff3 -p sample -t 8
```

The module aliases are also upstream aliases:

```sh
taf-quartet am ...
taf-quartet gf ...
taf-quartet te ...
taf-quartet cm ...
```

## Modules

```text
AssemblyMapper / am   reference-guided ordering and orientation of phased contigs
GapFiller / gf        long-read or contig based gap filling
TeloExplorer / te     telomeric repeat discovery and terminal telomere calls
CentroMiner / cm      centromeric tandem-repeat candidate discovery
```

Common input formats are FASTA for genomes, contigs, and gap-closer sequences;
GFF3 for optional TE and gene annotations in CentroMiner. The modules write
prefix-based FASTA, AGP, tabular reports, and optional plot files in the current
working directory.

## Container Contents

The image includes the upstream Python scripts plus the external tools called
by quarTeT:

```text
Python 3.10.20
minimap2 2.30
unimap 0.1
MUMmer4 4.0.1: nucmer, delta-filter, show-coords, mummerplot
TRF 4.10.0rc2
CD-HIT 4.8.1: cd-hit-est
BLAST+ 2.16.0: makeblastdb, blastn
tidk 0.2.65
gnuplot 6.0.4
R 4.5.3 with RIdeogram 0.2.2 and ggplot2 4.0.3
file, gzip, bash, GNU coreutils, and which
```

This keeps the upstream module set usable without asking users to assemble the
hidden helper commands manually.

## Notes And Boundaries

The image is native on both declared platforms:

```text
linux/amd64
linux/arm64
```

The upstream CLI is preserved. `taf-quartet AssemblyMapper ...` passes arguments
to the default `quartet` launcher. `taf-quartet quartet AssemblyMapper ...` uses
command mode explicitly. `taf-quartet minimap2 --version` or
`taf-quartet Rscript -e 'library(ggplot2)'` runs helper commands in the same
container environment.

Plotting dependencies are bundled, including RIdeogram, ggplot2, gnuplot, and
MUMmer plotting helpers. Upstream notes that conda-installed R may produce blank
PNG files in some environments while SVG generation is correct; use `--noplot`
for non-plotting runs or inspect generated SVG/PDF/PNG outputs for publication
work.

quarTeT uses local temporary directories and prefix-based outputs. Run separate
jobs in separate working directories or with distinct prefixes to avoid
overwriting intermediate files.

## Smoke Coverage

The package smoke checks are self-contained and offline. They verify:

```text
quartet help banner and module help
exact conda package versions for key dependencies
R package loading for RIdeogram and ggplot2
TeloExplorer on a tiny telomeric FASTA
AssemblyMapper on a tiny reference/contig pair
GapFiller on a tiny artificial gap and closer sequence
CentroMiner on a tiny tandem-repeat FASTA
MUMmer4 alignment helper path with nucmer, delta-filter, and show-coords
```

Smoke tests validate the container and small functional paths. They do not
replace scientific validation on real assemblies, ultra-long reads, or
centromere calls.

The TeloExplorer smoke uses a lower minimum-repeat threshold for its tiny
synthetic FASTA; upstream default thresholds remain unchanged for normal runs.

## Upstream

- Project: quarTeT
- Source: <https://github.com/aaranyue/quarTeT>
- Packaged release: <https://github.com/aaranyue/quarTeT/releases/tag/v1.2.5>
- Packaged source archive:
  <https://github.com/aaranyue/quarTeT/archive/refs/tags/v1.2.5.tar.gz>
- Source archive SHA256:
  `bebba09faf0848be44903677df0795ba0ede0315f4d15c519abc736ee81ddf6f`
- Upstream license: `NOASSERTION`; no explicit license file was found in the
  upstream `v1.2.5` source archive or GitHub license metadata.
- Citation: Lin et al. 2023, *Horticulture Research*
- DOI: <https://doi.org/10.1093/hr/uhad127>
- PMID: <https://pubmed.ncbi.nlm.nih.gov/37560017/>

## Maintainer Commands

```sh
taf check
taf build
docker build -t ghcr.io/taffish/quartet:1.2.5-r1 -f docker/Dockerfile .
taf publish --release --dry-run
```

## License

The TAFFISH packaging files are licensed under Apache-2.0. Upstream quarTeT
does not declare a clear source license in the packaged `v1.2.5` release, so the
upstream license metadata is recorded as `NOASSERTION`.
