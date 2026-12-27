quartet 1.3.2-r1  |  TAFFISH wrapper for quarTeT 1.3.2
Usage
  taf-quartet --help
  taf-quartet --version
  taf-quartet --compile quartet gf -h
  taf-quartet -- --help
  taf-quartet quartet --help
  taf-quartet quartet AssemblyMapper -h
  taf-quartet quartet GapFiller -h
  taf-quartet quartet TeloExplorer -h
  taf-quartet quartet CentroMiner -h
  --help and --version cover the wrapper. --compile prints shell code.
  -- ends wrapper options. Bare names run tools. Use quartet or quarTeT
  before modules. Upstream --help shows its version. It rejects --version.
  taf-quartet minimap2 --version
  taf-quartet nucmer --version
  taf-quartet Rscript -e "'library(ggplot2)'"

Before running
  Copy inputs to a fresh, writable directory per job. Keep originals elsewhere.
  Use trusted, simple names and prefixes without spaces or shell characters.
  Use unique first words in FASTA headers. Duplicates can replace records
  silently. The wrapper joins shell text and may split words or drop empty
  arguments. Keep both quote layers in the R example to avoid a shell error.
  Prefer scripts for complex expressions. Simple helpers can read stdin.
  Use files for modules. Check that all paths and link targets are mounted.
  AssemblyMapper can overwrite an input at an output path on the first run.
  Keep paths separate. Omitting --overwrite does not protect inputs.
  Avoid FASTA IDs starting with lowercase 'id'. TeloExplorer and the internal
  AssemblyMapper repeat check can omit them from .telo.info even with exit 0.
  Compare input IDs with the window TSV and the new report.

Examples and results
  AssemblyMapper (am) takes reference and contig FASTA files.
  taf-quartet quartet AssemblyMapper -r reference.fa -q phased_contigs.fa \
    -p Q -t 8 --noplot
  Inspect Q.draftgenome.fasta, its AGP and stats, and Q.contig.mapinfo.
  With --keep, unplaced records can still count as discarded in .mapinfo
  and fall outside .stat totals. Check the FASTA and AGP for full totals.
  Mapping can stop if no end repeats are found. To skip this check, run
  taf-quartet quartet AssemblyMapper -r reference.fa -q phased_contigs.fa \
    -p Q -t 8 --notelo --noplot
  GapFiller (gf) takes a draft FASTA and one or more files after -g.
  taf-quartet quartet GapFiller -d draft.fa -g ultra_long_contigs.fa \
    -p Q -t 8 --noplot
  Compare Q.genome.filled.fasta with the detail, modified AGP and stats.
  Without a valid gap or alignment, gf can stop. Join mode is experimental.
  Pair --joinonly with --enablejoin. Version 1.3.2 changes candidate scoring.
  TeloExplorer (te) reads FASTA and writes Q.telo.info and optional plots.
  taf-quartet quartet TeloExplorer -i genome.fa -c plant -p Q
  No repeat can mean exit 1. Check stderr and the new report. Omit -p or
  give a nonempty prefix. A dropped value can cause a parse error (exit 2).
  If te receives an empty prefix, tidk search can fail, leaving tmp/.txt
  (te exits 1 without a report or plots). Use te -m and am --teminrepeattimes
  values of 0 or more. Negatives can fail in tidk explore (exit 1 from te or
  am, partial files). In am, --notelo skips the check. A cached report can
  bypass it unless --overwrite forces a retry. Help skips these tidk calls.
  CentroMiner (cm) accepts FASTA and optional TE and gene GFF3, including
  readable gzip files. Inspect TandemRepeat/ and Candidates/ per record.
  taf-quartet quartet CentroMiner -i genome.fa --TE te.gff3 --gene genes.gff3 \
    -p Q -t 8
Check before trusting results
  Runs can replace results or reuse stale am/gf alignments, cm TRF data
  or te layouts in tmp/. In am/gf/cm, --overwrite targets selected files.
  Give every -g file a unique basename, even across folders. A collision
  can silently reuse the wrong alignment and change the result.
  am --groupcontig removes and recreates the <prefix>.groupcontig directory.
  Save its contents first. With -a mummer, mapping can stop at KeyError
  'refstart'. Prefer minimap2 or unimap. --extract-ref-flanks can include
  an extra base on each side. Check boundaries or skip that output.
  gf can report Closed with exit 0 yet write the wrong FASTA and AGP when
  a record mixes N runs shorter than 100 with runs of 100 or more.
  Avoid mixed runs. Keep a backup outside the output directory.
  Check each change in FASTA and AGP. AGP lists changed records only.
  In cm, blastn needs positive -e (0.0 and -0.0 fail). TRF needs -m from
  1 to 2000 and -r at least 1 (millions). For the fourth of six --trf values
  (PM), 75 and 80 worked. TRF rejected 0, 79 and 81. A bad -m can fail
  silently. Worker errors, including missing annotations, can leave missing
  or stale candidates despite exit 0. A cached DAT can bypass TRF even if
  -r or inputs change. If --overwrite fails to refresh it, cm can still
  write a new .tr.fasta from the old DAT and exit 0. Rerun in a clean
  directory. Check both streams and trace each DAT and output to this run.
  A fresh header-only table may mean no candidates. In *.tr.blast.gff3,
  coordinate digits can sort as text, reversing intervals and strand.
  This can skew the TR plot. Check numeric order and direction against
  tmp/blast/*.tr.blast. Avoid unchecked GFF3 and plots.
  Inspect plots for blank PNGs and compare with SVG where available.
  Use --noplot to skip ordinary figures. In am, omit --plot too. Together
  in either order, the flags can still overwrite the draft-to-reference PNG.
  Keep each run separate from earlier plots.

Backends and attribution
  Docker and Podman on linux/amd64 and linux/arm64
  TAFFISH_CONTAINER_BACKEND=docker taf-quartet quartet gf -h
  TAFFISH_CONTAINER_BACKEND=podman taf-quartet quartet gf -h
  Apptainer on linux/amd64 with a local SIF
  TAFFISH_CONTAINER_BACKEND=apptainer taf-quartet quartet gf -h
  Local tidk steps need no external database here despite clade warnings.
  quarTeT is MIT licensed. Cite Lin et al. 2023, Horticulture Research,
  DOI 10.1093/hr/uhad127. See /opt/quartet/THIRD-PARTY-NOTICES.txt.
