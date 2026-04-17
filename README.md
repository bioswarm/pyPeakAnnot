# ChIPseeker Python Migration

This repository now contains a standalone Python implementation of the
core `annotatePeak` workflow from
[ChIPseeker](https://bioconductor.org/packages/ChIPseeker).

## What It Does

The Python script implements the main peak annotation path:

- BED/tabular peak input
- GTF/GFF annotation input
- nearest gene/transcript assignment
- `distanceToTSS`
- genomic annotation categories:
  `Promoter`, `Exon`, `Intron`, `Downstream`, `Distal Intergenic`
- `sameStrand`, `ignoreOverlap`, `ignoreUpstream`, `ignoreDownstream`,
  `overlap="TSS"|"all"`
- `csAnno`-like result object with:
  `get_anno_stat()`, `drop_anno()`, `subset()`, `combine_csanno()`

## Quick Start

Command line:

```bash
python3 annotate_peak.py \
  --peak peaks.bed \
  --annotation annotation.gtf \
  --output annotated.tsv
```

Library usage:

```python
from annotate_peak import AnnotationDB, annotate_peak, combine_csanno

db = AnnotationDB("annotation.gtf")
res = annotate_peak("peaks.bed", db)

print(res)
print(res.get_anno_stat())

df = res.anno
filtered = res.drop_anno(10000)
```

## Script Interface

```text
python3 annotate_peak.py --peak PEAK --annotation ANNOTATION [options]
```

Main options:

- `--level {gene,transcript}`
- `--tss-upstream INT`
- `--tss-downstream INT`
- `--same-strand`
- `--ignore-overlap`
- `--ignore-upstream`
- `--ignore-downstream`
- `--overlap {TSS,all}`
- `--add-gene-annotation`
- `--output FILE`

## Validation

The single-file script is covered by local Python tests and
R-backed compatibility tests against ChIPseeker.

Current validation includes:

- default transcript-level annotation
- `sameStrand`
- `ignoreOverlap`
- `ignoreUpstream`
- `ignoreDownstream`
- `overlap="all"`
- negative-strand promoter behavior
- wider `tssRegion` handling
- object helpers like `subset`, `drop_anno`, and `combine_csanno`


## Upstream Background

The original R/Bioconductor package is ChIPseeker by Guangchuang Yu and
contributors. This repository still contains the original R package
source and metadata for reference.

If you use the original ChIPseeker in published research, cite:

- Q Wang, M Li, T Wu, L Zhan, L Li, M Chen, W Xie, Z Xie, E Hu, S Xu,
  G Yu. *Exploring epigenomic datasets by ChIPseeker*. Current
  Protocols, 2022, 2(10): e585.
- G Yu, LG Wang, QY He. *ChIPseeker: an R/Bioconductor package for ChIP
  peak annotation, comparision and visualization*. Bioinformatics.
  2015, 31(14):2382-2383.
