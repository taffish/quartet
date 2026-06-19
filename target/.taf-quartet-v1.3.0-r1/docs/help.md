quartet - TAFFISH wrapper for quarTeT 1.3.0

Usage:
  taf-quartet --help
  taf-quartet --version
  taf-quartet -- --help
  taf-quartet quartet <module> [module options]
  taf-quartet <helper-command> [args...]

Wrapper options:
  --help          show this TAFFISH help
  --version       show TAFFISH package version
  --compile       print generated shell instead of running
  --              pass following option-leading args to the default quartet command

Default upstream command:
  quartet

Upstream help:
  taf-quartet -- --help
  taf-quartet quartet --help
  taf-quartet quartet AssemblyMapper -h
  taf-quartet quartet GapFiller -h
  taf-quartet quartet TeloExplorer -h
  taf-quartet quartet CentroMiner -h

Modules:
  AssemblyMapper, am   reference-guided ordering/orientation of phased contigs
  GapFiller, gf        fill gaps using long reads or assembled long contigs
  TeloExplorer, te     identify telomeric repeats and chromosome-end telomeres
  CentroMiner, cm      identify centromeric tandem-repeat candidates

Examples:
  taf-quartet quartet AssemblyMapper -r reference.fa -q phased_contigs.fa \
    -p sample -t 8 --noplot

  taf-quartet quartet AssemblyMapper -r reference.fa -q phased_contigs.fa \
    -p sample -t 8 --notelo --noplot

  taf-quartet quartet GapFiller -d draft.fa -g ultra_long_contigs.fa \
    -p sample -t 8 --noplot

  taf-quartet quartet TeloExplorer -i genome.fa -c plant -p sample

  taf-quartet quartet CentroMiner -i genome.fa --TE te.gff3 --gene genes.gff3 \
    -p sample -t 8

Command mode:
  Use the explicit upstream command name for quarTeT modules because bare
  module names are treated as container executables when command mode is on.
  taf-quartet quartet --help
  taf-quartet minimap2 --version
  taf-quartet nucmer --version
  taf-quartet Rscript -e 'library(ggplot2)'

Container contents:
  The image installs upstream quarTeT as the Python package console command
  quartet. It also includes minimap2, unimap, MUMmer4, TRF, CD-HIT, BLAST+,
  tidk, gnuplot, R, RIdeogram, ggplot2, file, gzip, bash, GNU coreutils,
  and which. Python 3.12 is used because quarTeT 1.3.0 syntax does not run
  under Python 3.10.

Input and output notes:
  Main inputs are FASTA files. CentroMiner can also use optional TE and
  gene GFF3 annotations. Outputs are written in the current working
  directory with the requested prefix. Use separate working directories
  or distinct prefixes for parallel jobs.

Version 1.3.0 notes:
  Upstream now provides the quartet console entry point. AssemblyMapper adds
  --notelo, GapFiller join-mode handling was improved, gzip inputs are copied
  to a decompressed file instead of replacing the original, and logging now
  uses Python logging.

Plotting:
  Plotting dependencies are bundled. Use --noplot when figures are not
  needed or when running quick checks. Upstream notes that conda R can
  produce blank PNG in some environments while SVG generation is correct;
  inspect final figures before publication use.

Platforms:
  Native container builds are declared for linux/amd64 and linux/arm64.

License and citation:
  Upstream quarTeT 1.3.0 declares the MIT License. Citation:
  Lin et al. 2023, Horticulture Research.
  DOI: 10.1093/hr/uhad127
  PMID: 37560017

Smoke:
  Smoke tests cover the version/help banner, Python package import, exact
  dependency package versions, R package loading, TeloExplorer, AssemblyMapper,
  GapFiller, CentroMiner, and the MUMmer helper path on tiny offline inputs.
