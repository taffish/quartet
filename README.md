# quarTeT

quarTeT scaffolds contigs, fills assembly gaps and locates telomeric repeats and candidate centromeres.

quarTeT is developed by the [quarTeT project](https://github.com/aaranyue/quarTeT). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `quartet` · `1.3.2-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/quartet/1.3.2-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/quartet) and [GHCR](https://github.com/taffish/quartet/pkgs/container/quartet).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

quarTeT 1.3.2 provides `quartet` and its alias `quarTeT`. Both accept the modules `AssemblyMapper`, `GapFiller`, `TeloExplorer` and `CentroMiner`.

- Alignment helpers include `minimap2`, `unimap` and `nucmer`.
- Repeat and telomere tools include `trf` and `tidk`.

AssemblyMapper can overwrite inputs even without the overwrite option. CentroMiner can leave incomplete results after a successful exit and can reverse coordinates and strand in repeat annotations.

AssemblyMapper with `--groupcontig` removes the entire previous directory ending in `.groupcontig`. GapFiller can exit successfully even when its report and output disagree.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install quartet 1.3.2-r1
```

## Quick Start

Copy `reference.fa` and `phased_contigs.fa` to a fresh writable directory and keep separate backups because output files can overwrite inputs.

```sh
taf-quartet-v1.3.2-r1 quartet AssemblyMapper -r reference.fa -q phased_contigs.fa -p Q -t 8 --noplot
```

Check `Q.draftgenome.fasta` and `Q.draftgenome.agp` for the draft sequence and its layout.

## Usage

### Install and check

Install this release and check
the wrapper and the upstream banner separately.

```sh
taf install quartet 1.3.2-r1
taf-quartet --version
taf-quartet -- --help
taf-quartet quartet GapFiller -h
```

A bare module name such as `taf-quartet GapFiller` selects an executable with
that name. Use `taf-quartet quartet GapFiller` or `taf-quartet quartet gf`
instead. `--` ends wrapper option handling and preserves command dispatch.
`taf-quartet --compile quartet gf -h` prints the generated shell. Use the
upstream help banner to read its version. The upstream CLI rejects
`quartet --version` as an unknown module.

### TAFFISH help

```sh
taf-quartet-v1.3.2-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/quartet/1.3.2-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Commands and outputs

Choose **one command per fresh, writable directory**. Place the named inputs
in that directory. Keep a backup outside it. Avoid spaces and shell characters
in names, identifiers, prefixes and helper options. Use trusted inputs with
unique first words in the FASTA headers. The Python reader uses that word as a
key. A repeated key can silently replace an earlier record.

Keep input paths separate from every planned output. Even on its first
run, AssemblyMapper can overwrite a matching input, such as a `-q` file
named `quarTeT.draftgenome.fasta` in the working directory with the default
prefix. This happened with exit 0 and without `--overwrite`. That option
does not protect inputs.

Avoid FASTA identifiers starting with lowercase `id`. TeloExplorer and
the internal AssemblyMapper end-repeat check can omit those identifiers
from their reports even with exit 0. Compare the IDs being checked with
the rows in `tmp/*_telomeric_repeat_windows.tsv` and the new report.
For prefix `Q`, check `Q.telo.info` in TeloExplorer and
`tmp/Q.tig.telo.info` in AssemblyMapper when that check runs.

| Module and alias | Inputs | Primary results |
| --- | --- | --- |
| `AssemblyMapper`, `am` | Reference and contigs in FASTA | `*.draftgenome.fasta`, `*.draftgenome.agp`, `*.draftgenome.stat`, `*.contig.mapinfo` |
| `GapFiller`, `gf` | Draft FASTA and one or more files supplied to `-g` | `*.genome.filled.fasta`, `*.genome.filled.modified.agp`, `*.genome.filled.detail`, `*.genome.filled.stat` |
| `TeloExplorer`, `te` | Genome FASTA | `*.telo.info` and optional plots |
| `CentroMiner`, `cm` | Genome FASTA and optional TE and gene GFF3 | Files per record in `TandemRepeat/` and `Candidates/` |

```sh
taf-quartet quartet AssemblyMapper -r reference.fa -q phased_contigs.fa -p Q -t 8 --noplot
taf-quartet quartet GapFiller -d draft.fa -g ultra_long_contigs.fa -p Q -t 8 --noplot
taf-quartet quartet TeloExplorer -i genome.fa -c plant -p Q
taf-quartet quartet CentroMiner -i genome.fa --TE te.gff3 --gene genes.gff3 -p Q -t 8
```

Use plain FASTA for tools that pass input directly to external commands.
The upstream Python reader accepts gzip content, including a link to a
gzip file, without writing an uncompressed sibling. Keep the link target
visible in the container. The smoke suite tests the reader, and the wrapper
tests include compressed CentroMiner inputs.

The examples use `Q` as the prefix and request eight threads where
`-t 8` appears. The first two suppress plots. The last two request them.
A fresh CentroMiner candidate file may have only headers. Check the
annotations against the source rows as described below.

### What to check before using a result

These are behaviors of the packaged upstream release on small synthetic
files. Exit status alone cannot establish that a file is current or complete.

- **Working directory and names.** Each module writes into the current
  directory. Keep backups outside it. Use one fresh directory per run and
  trusted names, unique identifiers and simple prefixes. Repeated FASTA
  header keys can silently replace earlier records. Avoid spaces and shell
  characters even when quoted. The wrapper joins arguments as shell text.
  Words can split and empty arguments can disappear. An inner pair of quotes
  can preserve one argument, but upstream tools may split a path again.
  Prefer files over inline scripts. For example, keep both layers of quotes
  in `taf-quartet Rscript -e "'library(ggplot2)'"`. The former single
  layer can produce a shell syntax error.
- **Repeated runs.** Existing results may be replaced or left behind after
  a failure. A changed input or option can meet a cached alignment in
  AssemblyMapper or GapFiller, or old TRF data in CentroMiner.
  `--overwrite` requests a refresh of selected files. Use a new directory
  and inspect all relevant files, including plots and files under `tmp/`.
  TeloExplorer can reuse an earlier plotting AGP. Distinct prefixes alone
  do not isolate all files.
- **AssemblyMapper.** `--groupcontig` removes the entire
  `<prefix>.groupcontig/` directory before rebuilding it. Save its contents
  first. With `-a mummer`, mapping can stop with `KeyError: 'refstart'`
  after generating coordinates. Use minimap2 or unimap. On an internal
  mapping, `--extract-ref-flanks 6` gave seven extra bases on each side.
  Verify both endpoints or omit this optional file. End-repeat detection
  can exit 1 before mapping. If that step is unnecessary, use `--notelo`.
- **AssemblyMapper totals.** With `--keep`, unplaced records appended to
  the FASTA and AGP can still count toward `Total discarded` in
  `*.contig.mapinfo`. The `Total Size` in `*.draftgenome.stat` excludes
  these appended records. Read both the FASTA and AGP for the full total.
- **GapFiller.** Avoid mixing N runs shorter than 100 and runs of at least
  100 in one record. The program numbers all runs during selection but only
  splits at long runs during reconstruction. A short run before a long
  run gave exit 0 and a `Closed` line for the second gap, yet one N was
  written at the long gap instead of the reported 120 characters. The
  output length was 2,406 where the detail implied 2,525. Compare every
  reported change with both the FASTA and the modified AGP. The AGP lists
  changed records only. Give each `-g` input a unique basename, even in
  different directories. Reused alignments for identical basenames can
  select the wrong candidate in a single run. Missing valid gaps or
  alignments can stop the command. Use `--enablejoin` with `--joinonly`.
  Join mode remains experimental. Inspect the chosen source and range.
- **TeloExplorer.** With no detected repeat the program can exit 1.
  Read the diagnostic and check for a new `.telo.info` before using it.
  Omit `-p` or supply a nonempty prefix. If the wrapper loses an empty
  argument, the parser can reject `-p` with exit 2. If TeloExplorer
  actually receives an empty prefix, it can write `tmp/.txt` and then
  pass no output name to `tidk search`. That helper exits 2. TeloExplorer
  exits 1 without a new report or plots, including with a clade preset.
- **TeloExplorer and AssemblyMapper.** Use nonnegative integers for
  TeloExplorer `-m` and AssemblyMapper `--teminrepeattimes`. Zero worked
  in both. When `tidk explore` runs, it treats a negative value such as
  `-1` as an unknown option and exits 2. The module exits 1 and can leave
  partial files in `tmp/` before writing a report or mapping results.
  AssemblyMapper skips this step with `--notelo`. Reusing an existing
  `tmp/<prefix>.tig.telo.info` can mask the error until `--overwrite`
  forces the check again. Module help does not run these helpers.
- **CentroMiner.** A missing annotation or another worker failure can
  leave partial output, no candidate file or a stale file even with exit 0
  and a final “Done” message. Verify every input, check both streams and
  confirm the expected current files for each record. A fresh table with
  only headers can mean no candidates. In `*.tr.blast.gff3`, endpoints
  compared as text can reverse order and strand when digit counts differ.
  A forward 918 to 1048 match became 1048 to 918 on the minus strand.
  This also affected TR values for plotting. Compare numerically with
  `tmp/blast/*.tr.blast` and check `tmp/Rdata/*.tsv`. Avoid unverified
  annotations and plots. The candidate table uses a separate numeric path.
- **CentroMiner helper limits.** With or without plots, `blastn` requires
  a positive `-e`. Both `0.0` and `-0.0` fail, as do negative values. A run
  can leave an earlier candidate table untouched or produce none.
  TRF requires `-m` from 1 through 2000 and `-r` of at least 1 (in millions).
  A period outside that range can fail without a visible TRF error.
  If setting `--trf`, supply six integers. The fourth (PM) needs a matching
  TRF wait table. In these tests 75 and 80 worked, while 0, 79 and 81 failed.
  These helper failures can leave partial files even when CentroMiner
  prints “Done” and exits 0.
- **CentroMiner refresh failures.** The DAT name under `tmp/trfdat/` omits
  the input contents and `-r`. A cache hit can bypass TRF after either
  changes. Even with `--overwrite`, if TRF fails, CentroMiner can read
  the old DAT, write a new `*.tr.fasta` from it and exit 0. With changed
  input and `-r 0`, a run with no old DAT produced neither that intermediate
  nor a candidate table. With the old DAT present, changing `-r` from 0 to 3
  refreshed the DAT and changed the intermediate. Both runs with an old DAT
  produced identical header-only candidate tables. Use valid settings
  in a fresh directory. Check stdout and stderr, then verify the source
  and successful generation of every DAT and its downstream files.
  A recent timestamp alone cannot establish their origin.
- **Figures.** Rendering can leave empty, missing or stale files. Inspect
  each expected SVG, PNG or PDF. Compare PNG with SVG where both exist.
  A generic `Rplots.pdf` is incidental. To skip figures, use `--noplot`
  and omit `--plot` in AssemblyMapper. The `--plot` flag requests a separate
  draft-to-reference plot. With both flags in either order, AssemblyMapper
  can still write `<prefix>.draftgenome_map_ref.png` and replace an earlier
  image. Keep earlier plots outside the working directory.

## Technical Details

Release: [v1.3.2-r1](https://github.com/taffish/quartet/tree/v1.3.2-r1) · [Package manifest](https://github.com/taffish/quartet/blob/65190e16530d6f993de27c7f1be54387132d5483/taffish.toml) · Image: `ghcr.io/taffish/quartet:1.3.2-r1`

<details>
<summary>Package overview</summary>

This TAFFISH tool runs the unmodified [quarTeT 1.3.2 console program](https://github.com/aaranyue/quarTeT/tree/v1.3.2).
The versioned launcher is `taf-quartet-v1.3.2-r1`. The shorter command
selects the active installation. Command mode and piping stay enabled.
The wrapper adds no module options.

</details>

<details>
<summary>What changed in GapFiller</summary>

The [upstream release](https://github.com/aaranyue/quarTeT/releases/tag/v1.3.2)
changes how competing results are selected. In this version the implementation
weights each side's identity by its **matched-base count** for a fill.
For a join it divides the matched count in the selected overlap by the
configured flank length. A fill takes priority over a join. A later score of
the same type must be strictly higher to replace the earlier choice.
The two types of `CloserIdentity` are therefore different measures.
`--joinonly` also needs `--enablejoin`. Upstream marks join mode unstable.
Check the detail rows, FASTA and AGP together before using the result.

</details>

<details>
<summary>Runtime and coverage</summary>

Use a local image of `ghcr.io/taffish/quartet:1.3.2-r1` or the corresponding
SIF. Choose one backend for a given invocation.

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-quartet quartet gf -h
TAFFISH_CONTAINER_BACKEND=podman taf-quartet quartet gf -h
TAFFISH_CONTAINER_BACKEND=apptainer taf-quartet quartet gf -h
```

| Native image | Backends checked | Local checks |
| --- | --- | --- |
| linux/amd64 | Docker, rootless Podman, Apptainer | Offline smoke, four module calls, file writes, failure and repeat runs |
| linux/arm64 | Docker, rootless Podman | Offline smoke, four module calls, file writes, failure and repeat runs |

The wrapper mounts the current directory and home. Keep relative inputs,
link targets and output paths accessible. Allow writes in the job directory,
`tmp/` beneath it and the container scratch area. R and font tools can also
create caches under home. Run Docker with a suitable UID and GID if bind
mounts require them. Check file ownership on the host. The local tests used
a matching host identity with Docker, user mapping with rootless Podman
and an ordinary account with a read-only SIF.

Supply your own project files. These module calls work offline without
a separate reference database or model. The `tidk` utility can print
a missing-clades warning. The module runs its local `explore` and `search`
commands. No clade download is part of these tests. Independent networked
helper modes are outside this check.

The direct smoke suite uses a combined executable check and eight commands
in separate offline environments. It covers the versions, console, gzip
link reader, R libraries, each module and MUMmer helpers. A working
`nucmer` command does not guarantee that AssemblyMapper can read its
output. The examples and regression checks use artificial files. They
check invocation, writes and selected fields. No biological conclusions
or production performance measurements follow from these checks.

</details>

<details>
<summary>Image contents</summary>

The image installs the bundled upstream source with Python 3.12.13 and
retains the `quarTeT` console alias. Helper commands include
`taf-quartet minimap2 --version` and `taf-quartet nucmer --version`.

| Component | Version in the image |
| --- | --- |
| minimap2 and unimap | 2.30 and 0.1 |
| MUMmer4 including nucmer, delta-filter, show-coords and mummerplot | 4.0.1 (mummerplot reports 3.5) |
| TRF and CD-HIT | 4.10.0-rc.2 and 4.8.1 |
| BLAST+ including makeblastdb and blastn | 2.16.0 |
| tidk and gnuplot | 0.2.65 and 6.0.4 |
| R, RIdeogram and ggplot2 | 4.5.3, 0.2.2 and 4.0.3 |

Both images provide `file`, `gzip`, Bash, `which` and GNU coreutils. The Conda distribution of MUMmer supplies the
`annotate` executable found in the image. The libgd tool of that name is
not available there.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Sources and notices

- [quarTeT v1.3.2 source](https://github.com/aaranyue/quarTeT/tree/eebc6cde80e72e6e707ac04a4b320bf6432b7520)
- [Source archive](https://github.com/aaranyue/quarTeT/archive/refs/tags/v1.3.2.tar.gz) with SHA256 `eafa807647193266711d8e4be77fbbb73eb9513c129624fa2b914b1f770f7435`
- Lin et al. 2023, *Horticulture Research*, [DOI 10.1093/hr/uhad127](https://doi.org/10.1093/hr/uhad127), [PMID 37560017](https://pubmed.ncbi.nlm.nih.gov/37560017/)

The TAFFISH packaging uses [Apache-2.0](LICENSE). The upstream package
uses MIT. Its source and license are in `/opt/quartet`. Other components
retain their own terms. Preserve the [third-party notices](docs/THIRD-PARTY-NOTICES.txt),
including the source and patch locations, when redistributing. The same
file is in `/opt/quartet/THIRD-PARTY-NOTICES.txt`. Inspect
`/opt/conda/conda-meta/` and `/opt/conda/share/quartet-notices/` for the
specific platform builds. Channel metadata and system packages can
change on a rebuild. Recheck those records and the commands above.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
