
# RegMod

[![Nextflow](<https://img.shields.io/badge/nextflow%20DSL2-%E2%89%A524.04.2-23aa62.svg>)](https://www.nextflow.io/)
[![run with conda](<http://img.shields.io/badge/run%20with-conda-3EB049?labelColor=000000&logo=anaconda>)](https://docs.conda.io/en/latest/)
[![run with docker](<https://img.shields.io/badge/run%20with-docker-0db7ed?labelColor=000000&logo=docker>)](https://www.docker.com/)
[![run with singularity](<https://img.shields.io/badge/run%20with-singularity-1d355c.svg?labelColor=000000>)](https://sylabs.io/docs/)
[![Demo data](<https://img.shields.io/badge/demo%20data-10.5281%2Fzenodo.25691615-1073c8?labelColor=000000>)](https://doi.org/10.5281/zenodo.25691615)

**RegMod** is a Nextflow pipeline that predicts poly(A) tail lengths and m6A modifications together from Oxford Nanopore direct RNA sequencing data.

<img width="4289" height="1217" alt="RegMod pipeline overview" src="https://github.com/user-attachments/assets/5614b111-75d7-433a-816b-24405e4cad63" />

## Table of contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Run RegMod on your data](#run-regmod-on-your-data)
  - [1. Prepare a samplesheet](#1-prepare-a-samplesheet)
  - [2. Run the pipeline](#2-run-the-pipeline)
  - [3. Compare conditions with xPore (optional)](#3-compare-conditions-with-xpore-optional)
  - [Parameters](#parameters)
- [Run the demo](#run-the-demo)
- [Output](#output)
  - [Output folders](#output-folders)
  - [m6A annotation table](#m6a-annotation-table)
  - [poly(A) annotation table](#polya-annotation-table)
  - [Filter m6A sites by feature](#filter-m6a-sites-by-feature)
  - [Downstream use](#downstream-use)
- [Credits](#credits)
- [Support](#support)
- [Citations](#citations)

## Overview

RegMod starts from raw FAST5 files and produces annotated tables of poly(A) tail lengths and m6A sites. It can also compare RNA modification levels between conditions using xPore.

1. **Basecalling:** Guppy converts raw FAST5 signal into FASTQ.
2. **Indexing:** FASTQ files are merged and converted to FASTA, then indexed with f5c.
3. **Alignment:** minimap2 aligns the reads to your reference transcriptome.
4. **Sorting:** SAMtools converts the alignments to sorted, indexed BAM files and writes an alignment summary.
5. **Downstream analysis,** in parallel paths:
   - **m6A:** f5c eventalign aligns the raw signal to the reference, m6Anet predicts m6A sites at single-nucleotide resolution, and a script annotates them with transcript and gene features.
   - **poly(A):** Nanopolish estimates the tail length of each read, and a script annotates the estimates with transcript and gene information.
   - **Differential modification (optional):** xPore identifies sites whose modification levels differ between conditions.

## Requirements

- Linux with an NVIDIA GPU
- [Nextflow](https://www.nextflow.io/docs/latest/install.html) 24.04.2 or later (developed with 25.10.0)
- [Singularity](https://sylabs.io/docs/) or [Apptainer](https://apptainer.org/), which provides the other tools as containers
- Guppy 6.3.2 or earlier, installed separately. RegMod needs the `--fast5_out` option, which is deprecated and due to be removed from newer versions.
- 32 GB of memory

## Installation

```bash
git clone https://github.com/ssomalra/RegMod.git
cd RegMod
```

Then open `nextflow.config` and:

- Set `guppy_package` to the folder where Guppy is installed, or pass `--guppy_package` each time you run the pipeline.
- Check that the execution settings suit your computing environment.

To check your setup before using your own data, [run the demo](#run-the-demo).

## Run RegMod on your data

### 1. Prepare a samplesheet

Create a CSV file, such as `samplesheet.csv`, with one row per sample:

```csv
sample,condition,replicate,fast5_dir,flowcell_id,sequencing_kit,reference,gtf
CELL_LINE_1,control,1,/path/to/fast5_files/,FLO-MIN106,SQK-RNA002,/path/to/transcriptome.fa,/path/to/annotation.gtf
CELL_LINE_2,treated,1,/path/to/fast5_files/,FLO-MIN106,SQK-RNA002,/path/to/transcriptome.fa,/path/to/annotation.gtf
```

All columns are required, and values cannot contain spaces.

| Column             | Description                                                                         |
| :----------------- | :---------------------------------------------------------------------------------- |
| `sample`         | Unique sample name, used to name the output files                                   |
| `condition`      | Experimental condition, such as `control` or `treated`                          |
| `replicate`      | Replicate number, starting at 1                                                     |
| `fast5_dir`      | Folder containing the sample's FAST5 files                                          |
| `flowcell_id`    | Flow cell used for sequencing, such as `FLO-MIN106`                               |
| `sequencing_kit` | Sequencing kit, such as `SQK-RNA002`                                              |
| `reference`      | Reference **transcriptome** in FASTA format (`.fa`, `.fna` or `.fasta`) |
| `gtf`            | Gene annotation in GTF format, matching the reference transcriptome                 |

### 2. Run the pipeline

From the `RegMod` folder:

```bash
nextflow run . \
   -profile singularity \
   --input samplesheet.csv \
   --outdir <OUTDIR>
```

If a run stops partway, add `-resume` to the same command to continue from the last completed step.

> [!WARNING]
> Provide pipeline parameters on the command line or with Nextflow's `-params-file` option. Custom config files, including those given with `-c`, can set any configuration _**except for parameters**_; see the [nf-core documentation](https://nf-co.re/docs/usage/getting_started/configuration#custom-configuration-files).

### 3. Compare conditions with xPore (optional)

To find sites with different modification levels between conditions, include at least two conditions in the samplesheet and turn on xPore:

```bash
nextflow run . \
   -profile singularity \
   --input samplesheet.csv \
   --outdir <OUTDIR> \
   --run_xpore true \
   --xpore_model /path/to/kmer_model.csv
```

`--xpore_model` is the k-mer signal model that xPore uses as its prior. It must match your sequencing kit.

### Parameters

| Parameter               | Default                    | Description                                                      |
| :---------------------- | :------------------------- | :--------------------------------------------------------------- |
| `--input`             | `./samplesheet.csv`      | Path to the samplesheet                                          |
| `--outdir`            | none, required             | Folder for the results                                           |
| `--guppy_package`     | set in `nextflow.config` | Folder where Guppy is installed                                  |
| `--merged_output`     | `merged_reads`           | Name used for the merged read and alignment files                |
| `--nanopolish_chunks` | `5`                      | Number of parts each sample is split into for poly(A) estimation |
| `--n_processes`       | `4`                      | Number of processes for m6Anet data preparation                  |
| `--num_iterations`    | `1000`                   | Number of m6Anet inference iterations                            |
| `--run_xpore`         | `false`                  | Run the xPore comparison                                         |
| `--xpore_model`       | none                       | k-mer model for xPore, needed with `--run_xpore true`          |
| `--xpore_processes`   | `5`                      | Number of processes for xPore                                    |

## Run the demo

A small HEK293T dataset (12,000 reads) is available on [Zenodo](https://doi.org/10.5281/zenodo.25691615) to test your setup.

```bash
# Get the pipeline
git clone https://github.com/ssomalra/RegMod.git
cd RegMod

# Download the demo data and unpack it inside the RegMod folder
wget -O regmod_demo.tar.gz "https://zenodo.org/records/25691615/files/regmod_demo.tar.gz?download=1"
tar -xzf regmod_demo.tar.gz

# Run the demo
nextflow run . \
   -profile test,singularity \
   --guppy_package /path/to/ont-guppy \
   --outdir demo_results
```

Before running, check that the execution settings in `nextflow.config` suit your computing environment.

The main results are written to `demo_results/annotate/`.

## Output

The main results are two tab-separated tables per sample, in the `annotate/` folder:

- `<sample>_m6A_annotated.tsv`
- `<sample>_polyA_annotated.tsv`

### Output folders

| Folder             | Contents                                                        |
| :----------------- | :-------------------------------------------------------------- |
| `annotate/`      | **Annotated m6A and poly(A) tables**                      |
| `guppy/`         | Basecalled reads and sequencing summary                         |
| `f5c/`           | Merged reads, index files and eventalign output                 |
| `minimap2/`      | Alignments in SAM format                                        |
| `samtools/`      | Sorted and indexed BAM files, and alignment summaries           |
| `m6anet/`        | m6Anet predictions before annotation                            |
| `split/`         | Reads split into parts for poly(A) estimation                   |
| `nanopolish/`    | poly(A) estimates for each part                                 |
| `combine/`       | poly(A) estimates for the whole sample, before annotation       |
| `xpore/`         | xPore results, only with `--run_xpore true`                   |
| `pipeline_info/` | Nextflow run reports, software versions and the parameters used |

### m6A annotation table

Each m6A site has several rows, one for each annotated feature it overlaps.

| Column             | Description                                                                              |
| :----------------- | :--------------------------------------------------------------------------------------- |
| `chr`            | Chromosome containing the m6A site                                                       |
| `mod_start`      | Start coordinate of the predicted m6A site                                               |
| `mod_end`        | End coordinate of the predicted m6A site                                                 |
| `strand`         | Strand of the feature (+ or -)                                                           |
| `feature`        | Annotated feature type, such as gene, transcript or exon                                 |
| `transcript_pos` | Position of the predicted m6A site within the transcript                                 |
| `feature_start`  | Start coordinate of the annotated feature                                                |
| `feature_end`    | End coordinate of the annotated feature                                                  |
| Columns 9-12       | m6Anet results: `n_reads`, `probability_modified`, `kmer` and `mod_ratio`        |
| Columns 13+        | Feature metadata: `gene_id`, `transcript_id`, then every other attribute in your GTF |

### poly(A) annotation table

Each row is one read.

| Column           | Description                                                                                                                          |
| :--------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| `chr`          | Chromosome of the transcript the read aligned to                                                                                     |
| `start`        | Start coordinate of that transcript                                                                                                  |
| `end`          | End coordinate of that transcript                                                                                                    |
| `readname`     | Nanopore read identifier                                                                                                             |
| `polya_length` | Estimated poly(A) tail length from Nanopolish                                                                                        |
| `strand`       | Strand of the transcript (+ or -)                                                                                                    |
| Columns 7-12     | Other Nanopolish results: `position`, `leader_start`, `adapter_start`, `polya_start`, `transcript_start` and `read_rate` |
| Columns 13+      | Transcript metadata: `gene_id`, `transcript_id`, then every other transcript-level attribute in your GTF                         |

> [!NOTE]
> In both tables, the metadata columns come directly from your GTF file, so their names and number depend on the annotation source. For example, one GTF may provide `gene_biotype` where another provides `gene_type`. Only `gene_id` and `transcript_id` are required in the GTF.

### Filter m6A sites by feature

Use `awk` to keep only the feature you want from the m6A table. The feature type is in column 5, and `NR==1` keeps the header:

```bash
awk -F'\t' 'NR==1 || $5=="<FEATURE>"' <sample>_m6A_annotated.tsv > <sample>_m6A_<FEATURE>.tsv
```

**Gene-level sites:** one row per site, with gene attributes such as `gene_id`.

```bash
awk -F'\t' 'NR==1 || $5=="gene"' HEK293_rep1_m6A_annotated.tsv > HEK293_rep1_m6A_gene.tsv
```

**Transcript-level sites:** includes both transcript and gene attributes, because each transcript belongs to a gene.

```bash
awk -F'\t' 'NR==1 || $5=="transcript"' HEK293_rep1_m6A_annotated.tsv > HEK293_rep1_m6A_transcript.tsv
```

Feature names depend on your GTF. To list the ones in your table:

```bash
tail -n +2 HEK293_rep1_m6A_annotated.tsv | cut -f5 | sort | uniq -c
```

The poly(A) table has no feature column, so these filters do not apply to it.

### Downstream use

Both tables can be loaded into R, Python or a spreadsheet for plotting, correlation or enrichment analyses. The first three columns are genomic coordinates, so the tables can be converted to BED format for genome browsers, such as IGV or the UCSC Genome Browser, and for tools such as BEDTools.

## Credits

RegMod was originally written by Sahiti Somalraju.

We thank the following people for their extensive assistance in the development of this pipeline:

- David Schaeper

## Support

For questions or problems, please open an [issue](https://github.com/ssomalra/RegMod/issues).

## Citations

<!-- TODO nf-core: Add citation for pipeline after first release. -->

References for the tools used by the pipeline are listed in [`CITATIONS.md`](CITATIONS.md).

This pipeline uses code and infrastructure developed and maintained by the [nf-core](https://nf-co.re) community, reused here under the [MIT license](https://github.com/nf-core/tools/blob/main/LICENSE).

> **The nf-core framework for community-curated bioinformatics pipelines.**
>
> Philip Ewels, Alexander Peltzer, Sven Fillinger, Harshil Patel, Johannes Alneberg, Andreas Wilm, Maxime Ulysse Garcia, Paolo Di Tommaso & Sven Nahnsen.
>
> _Nat Biotechnol._ 2020 Feb 13. doi: [10.1038/s41587-020-0439-x](https://dx.doi.org/10.1038/s41587-020-0439-x).
