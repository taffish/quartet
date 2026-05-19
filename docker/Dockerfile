FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG QUARTET_VERSION=1.2.5
ARG QUARTET_SHA256=bebba09faf0848be44903677df0795ba0ede0315f4d15c519abc736ee81ddf6f

USER root
ENV DEBIAN_FRONTEND=noninteractive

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

RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "python=3.10.20" \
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
 && micromamba clean -a -y

ENV PATH=/opt/quartet:/opt/conda/bin:${PATH}
ENV LD_LIBRARY_PATH=/opt/conda/lib
ENV PYTHONNOUSERSITE=1
ENV MPLBACKEND=Agg

USER root

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/aaranyue/quarTeT/archive/refs/tags/v${QUARTET_VERSION}.tar.gz" \
      -o quartet.tar.gz; \
    echo "${QUARTET_SHA256}  quartet.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/quartet; \
    tar -xzf quartet.tar.gz --strip-components=1 -C /opt/quartet; \
    chmod -R a+rX /opt/quartet; \
    chmod 0755 /opt/quartet/quartet.py /opt/quartet/quartet_*.py; \
    printf '%s\n' '#!/usr/bin/env bash' 'python3 /opt/quartet/quartet.py "$@"' > /usr/local/bin/quartet; \
    chmod 0755 /usr/local/bin/quartet; \
    ln -sf /usr/local/bin/quartet /usr/local/bin/quarTeT; \
    rm -rf /tmp/build

RUN set -eux; \
    quartet --help | grep -F "version ${QUARTET_VERSION}" >/dev/null; \
    quartet AssemblyMapper -h | grep -F "REFERENCE_GENOME" >/dev/null; \
    quartet GapFiller -h | grep -F "DRAFT_GENOME" >/dev/null; \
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
    rm -rf /tmp/taf-quartet-check

WORKDIR /root

ENTRYPOINT []
CMD ["/bin/bash"]

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=quartet
