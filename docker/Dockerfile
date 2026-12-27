FROM mambaorg/micromamba:1.5.10-bookworm-slim@sha256:e3797091302382ea841498bc93a7b0a50f7c1448333d5e946d2d1608d0c5f43d

USER root
ENV DEBIAN_FRONTEND=noninteractive

# Signed Bookworm repositories roll. Compare installed versions on rebuild.
RUN set -eux; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            coreutils \
            curl \
            debianutils \
            file \
            findutils \
            gzip \
            grep \
            sed; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

USER mambauser

# Keep the released solver and direct versions. Recheck channel metadata and
# /opt/conda/conda-meta on rebuild. Retain package notices before cache cleanup.
# Older libmamba can fail spawning link scripts with a high NOFILE limit
# (mamba-org/mamba#2501). Limit only this build step, never the runtime.
RUN set -e; \
    limit="$(ulimit -n)"; echo "Build NOFILE before: $limit"; \
    if [ "$limit" = unlimited ] || [ "$limit" -ge 1048576 ]; then ulimit -n 65536; fi; \
    echo "Build NOFILE during install: $(ulimit -n)"; \
    CONDA_PKGS_DIRS=/tmp/micromamba-pkgs micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "python=3.12.13" \
      "pip=26.1.2" \
      "setuptools=82.0.1" \
      "wheel=0.47.0" \
      "minimap2=2.30" \
      "unimap=0.1" \
      "mummer4=4.0.1" \
      "trf=4.10.0rc2" \
      "cd-hit=4.8.1" \
      "blast=2.16.0" \
      "tidk=0.2.65" \
      "r-base=4.5.3" \
      "r-rideogram=0.2.2" \
      "r-ggplot2=4.0.3" \
      "gnuplot=6.0.4" \
 && ( set -e; for pkg in /tmp/micromamba-pkgs/*; do \
        if [ -d "$pkg/info" ]; then \
          dst="/opt/conda/share/quartet-notices/${pkg##*/}"; mkdir -p "$dst"; \
          for member in licenses about.json; do \
            if [ -e "$pkg/info/$member" ]; then cp -R "$pkg/info/$member" "$dst/"; fi; \
          done; \
        fi; \
      done ) \
 && CONDA_PKGS_DIRS=/tmp/micromamba-pkgs micromamba clean -a -y \
 && rm -rf /tmp/micromamba-pkgs

ENV PATH=/opt/conda/bin:${PATH}
ENV LD_LIBRARY_PATH=/opt/conda/lib
ENV PYTHONNOUSERSITE=1
ENV MPLBACKEND=Agg

USER root

WORKDIR /tmp/build

# Stop on archive drift. Reconcile tag, commit and file hashes before repinning.
ARG QUARTET_VERSION=1.3.2
ARG QUARTET_SHA256=eafa807647193266711d8e4be77fbbb73eb9513c129624fa2b914b1f770f7435

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/aaranyue/quarTeT/archive/refs/tags/v${QUARTET_VERSION}.tar.gz" \
      -o quartet.tar.gz; \
    echo "${QUARTET_SHA256}  quartet.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/quartet; \
    tar -xzf quartet.tar.gz --strip-components=1 -C /opt/quartet; \
    chmod -R a+rX /opt/quartet; \
    python3 -m pip install --no-cache-dir --no-deps --no-build-isolation /opt/quartet; \
    ln -sf /opt/conda/bin/quartet /usr/local/bin/quarTeT; \
    rm -rf /tmp/build

RUN set -eux; \
    python3 --version | grep -F "Python 3.12" >/dev/null; \
    quartet --help | grep -F "version ${QUARTET_VERSION}" >/dev/null; \
    python3 -c "import quartet; print(quartet.__version__)" | grep -Fx "${QUARTET_VERSION}" >/dev/null; \
    python3 -c 'import gzip, os; seq="ACGT"*10; gzip.open("/tmp/q.fa.gz","wt").write(">chr1\n"+seq+"\n"); os.symlink("/tmp/q.fa.gz", "/tmp/q.link.fa.gz"); from quartet import util; d=util.readFastaAsDict("/tmp/q.link.fa.gz"); assert d["chr1"] == seq'; \
    rm -f /tmp/q.fa.gz /tmp/q.link.fa.gz; \
    quartet AssemblyMapper -h | grep -F "REFERENCE_GENOME" >/dev/null; \
    quartet AssemblyMapper -h | grep -F -- "--notelo" >/dev/null; \
    quartet GapFiller -h | grep -F "DRAFT_GENOME" >/dev/null; \
    quartet GapFiller -h | grep -F -- "--join-min-overlap" >/dev/null; \
    quartet TeloExplorer -h | grep -F "GENOME" >/dev/null; \
    quartet CentroMiner -h | grep -F "GENOME_FASTA" >/dev/null; \
    command -v minimap2 >/dev/null; \
    command -v unimap >/dev/null; \
    command -v nucmer >/dev/null; \
    command -v delta-filter >/dev/null; \
    command -v show-coords >/dev/null; \
    command -v mummerplot >/dev/null; \
    command -v trf >/dev/null; \
    command -v cd-hit-est >/dev/null; \
    command -v makeblastdb >/dev/null; \
    command -v blastn >/dev/null; \
    command -v tidk >/dev/null; \
    command -v gnuplot >/dev/null; \
    command -v Rscript >/dev/null; \
    command -v file >/dev/null; \
    command -v gzip >/dev/null; \
    command -v which >/dev/null; \
    micromamba list -p /opt/conda | grep -E 'minimap2[[:space:]]+2\.30' >/dev/null; \
    micromamba list -p /opt/conda | grep -E 'mummer4[[:space:]]+4\.0\.1' >/dev/null; \
    micromamba list -p /opt/conda | grep -E 'blast[[:space:]]+2\.16\.0' >/dev/null; \
    micromamba list -p /opt/conda | grep -E 'tidk[[:space:]]+0\.2\.65' >/dev/null; \
    Rscript -e 'library(RIdeogram); library(ggplot2)' >/dev/null

RUN set -eux; \
    mkdir -p /tmp/taf-quartet-check; \
    cd /tmp/taf-quartet-check; \
    python3 -c 'seq="TTTAGGG"*200+"ACGT"*3000+"CCCTAAA"*200; open("genome.fa","w").write(">chr1\n"+seq+"\n")'; \
    quartet TeloExplorer -i genome.fa -c plant -m 10 -p smoke --noplot >/tmp/taf-quartet-telo.log 2>&1; \
    test -s smoke.telo.info; \
    grep -F "chr1" smoke.telo.info >/dev/null; \
    cd /; \
    rm -rf /tmp/taf-quartet-check /tmp/taf-quartet-telo.log

WORKDIR /root

ENTRYPOINT []
CMD ["/bin/bash"]

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=quartet

# Keep the notices with the image when the source checkout is absent.
COPY --chmod=0644 docs/THIRD-PARTY-NOTICES.txt /opt/quartet/THIRD-PARTY-NOTICES.txt
