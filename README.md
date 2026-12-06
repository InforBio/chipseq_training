# ChIP-seq Data Analysis in Galaxy

A hands-on training for biologists, from raw reads to peaks and differential binding, run by the [InforBio](https://inforbio.github.io/) bioinformatics platform (IBPS, Sorbonne Université).

**👉 Slides and course website: <https://inforbio.github.io/chipseq_training/>**

| Session | Topic | Slides |
|---|---|---|
| 1 | Introduction to ChIP-seq & sequencing quality control | [session1](https://inforbio.github.io/chipseq_training/session1.html) |
| 2 | Exploring ChIP-seq data: BAM cleaning, ChIP QC, coverage tracks, IGV | [session2](https://inforbio.github.io/chipseq_training/session2.html) |
| 3 | Peak calling & reproducibility: MACS2, FRiP, IGV/UCSC, IDR, ChIP-R | [session3](https://inforbio.github.io/chipseq_training/session3.html) |
| 4 | Differential binding & peak annotation: DiffBind, deepTools, ChIPseeker | [session4](https://inforbio.github.io/chipseq_training/session4.html) |
| 5 | Recap & a reusable Galaxy workflow, using public data | [session5](https://inforbio.github.io/chipseq_training/session5.html) |

Press `S` during a presentation for the speaker notes, `F` for full screen, `Esc` for the slide overview.

## Format

- **Audience**: biologists with little or no programming experience
- **Tools**: everything runs in [Galaxy](https://artbio.snv.jussieu.fr) (ARTbio server), plus the [IGV](https://igv.org/) and [UCSC](https://genome.ucsc.edu/) genome browsers
- **Hands-on**: light-background slides marked ✋

## Data

HORMAD1 ChIP-seq in mouse testis, WT, Hormad1KO (control) and Iho1KO, 2 replicates each, from [Biot et al., 2024, *Mol Cell*](https://doi.org/10.1016/j.molcel.2024.04.001) (GEO [GSE262343](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE262343)).
Reads are restricted to chromosome 9 (mm10) to keep Galaxy jobs short. The FASTQ files are in the Galaxy data library [ChipSeq_Training → Raw Data](https://artbio.snv.jussieu.fr/libraries/folders/Ff0ef325a596d7ea5).

## Build the slides locally

The site is a [Quarto](https://quarto.org/) website (reveal.js slides):

```bash
quarto preview          # live preview while editing
quarto render           # full build into _site/
quarto publish gh-pages # build and publish to GitHub Pages
```

## License

Code: MIT. Content: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), InforBio.
