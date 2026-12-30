<p align="center">
  <img src="assets/banner.svg" alt="nextflow-wgs-practice: from FASTQ to VCF with Nextflow" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Nextflow-DSL2-0DC09D?logo=nextflow&logoColor=white" alt="Nextflow DSL2">
  <img src="https://img.shields.io/badge/GATK4-variant%20calling-1F6FEB" alt="GATK4">
  <img src="https://img.shields.io/badge/reference-hg38%20chr21-6E56CF" alt="hg38 chr21">
  <img src="https://img.shields.io/badge/reads-paired--end-F59E0B" alt="Paired-end reads">
</p>

<p align="center">
  <a href="#-workflow">Workflow</a> ·
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-input">Input</a> ·
  <a href="#-output">Output</a> ·
  <a href="#-project-structure">Structure</a> ·
  <a href="#-references">References</a>
</p>

---

## 📖 About

A DNA sequencing analysis pipeline covering the whole process from raw data quality control to variant calling.

A personal project to learn Nextflow, built by studying the official training material, nf-core/sarek and a GATK tutorial. It will be continuously updated as I keep learning and exploring Nextflow.

## 🔄 From Python to Nextflow

This project is the next step after [python-wgs-practice](https://github.com/jeong2624/python-wgs-practice): I rebuilt its germline workflow in Nextflow.

| | Python version | Nextflow version |
|---|---|---|
| Workflow control | Classes and `subprocess` | DSL2 processes and channels |
| Read QC / trimming | FastQC, sickle | fastp |
| Alignment | BWA-MEM2 | BWA-MEM |
| Duplicate marking | SAMtools | Picard |
| Variant filtering | – | GATK hard filtering |
| Somatic calling, annotation | Included | Not yet |

## 🧬 Workflow

```mermaid
flowchart TD
    A([Paired FASTQ]) --> B[fastp<br/>QC & trimming]
    R([hg38 chr21 FASTA]) --> I[BWA index]
    B --> C[BWA-MEM<br/>alignment]
    I --> C
    C --> D[Picard SortSam]
    D --> E[Picard MarkDuplicates]
    E --> F[GATK BaseRecalibrator]
    K([Known sites VCF]) --> F
    F --> G[GATK ApplyBQSR]
    G --> H[HaplotypeCaller<br/>gVCF]
    H --> J[GenotypeGVCFs]
    J --> S[Select SNPs] --> SF[Hard filter SNPs]
    J --> N[Select INDELs] --> NF[Hard filter INDELs]
    SF --> M[Picard MergeVcfs]
    NF --> M
    M --> O([Final VCF])
```

## 🚀 Quick start

### Requirements

The following commands must be available on your `PATH`:

| Tool | Used for |
|---|---|
| [Nextflow](https://www.nextflow.io/) | Workflow execution |
| [fastp](https://github.com/OpenGene/fastp) | Read QC and trimming |
| [BWA](https://github.com/lh3/bwa) | Indexing and alignment |
| [SAMtools](http://www.htslib.org/) | SAM to BAM conversion |
| [Picard](https://broadinstitute.github.io/picard/) | Sorting, duplicate marking, VCF merging |
| [GATK4](https://gatk.broadinstitute.org/) | BQSR, variant calling and filtering |

### Run

```bash
git clone https://github.com/jeong2624/nextflow-wgs-practice.git
cd nextflow-wgs-practice

nextflow run main.nf --input sample_info.csv
```

To also draw the DAG (requires Graphviz):

```bash
nextflow run main.nf --input sample_info.csv -with-dag DNA-seq_workflow.png
```

## 📥 Input

> **Note:** The pipeline has so far been tested with a single sample.

`--input` takes a CSV sample sheet:

```csv
patient,sample,lane,platform,fastq_1,fastq_2
sample,sample,L001,illumina,./data/01-Raw_data/sample_1.fastq.gz,./data/01-Raw_data/sample_2.fastq.gz
```

| Parameter | Default |
|---|---|
| `--input` | required |
| `--genome` | `data/00-Ref/hg38_chr21.fa` |
| `--known_sites_vcf` | `data/00-Ref/Known_sites/*.{vcf,vcf.gz}` |

## 📤 Output

```text
reports/
├── Fastp/                               # QC reports (HTML, JSON), trimmed reads
├── BWA/                                 # index files and aligned BAM
├── GATK4/                               # processed BAM, gVCF, intermediate VCFs
├── <sample>.output_variants.vcf.gz      # ✅ final filtered variants
└── <sample>.output_variants.vcf.gz.tbi
```

Many intermediate files are symlinks into Nextflow's `work/` directory, so deleting `work/` breaks them.

<details>
<summary><b>Hard-filtering thresholds</b></summary>

A variant is flagged when it matches any condition.

| Annotation | SNP | INDEL |
|---|---|---|
| QD | < 2.0 | < 2.0 |
| QUAL | < 30.0 | < 30.0 |
| SOR | > 3.0 | – |
| FS | > 60.0 | > 200.0 |
| MQ | < 40.0 | – |
| MQRankSum | < -12.5 | – |
| ReadPosRankSum | < -8.0 | < -20.0 |
| ExcessHet | > 54.69 | > 54.69 |

</details>

## 📁 Project structure

```text
nextflow-wgs-practice/
├── main.nf                  # pipeline definition
├── sample_info.csv          # example sample sheet
├── workflow_parameter.json  # parameter descriptions
├── create_DAG.sh            # run and draw the DAG
├── test.sh                  # test run, then removes work/ and symlinks
├── assets/                  # README images
└── data/
    ├── 00-Ref/              # chr21 reference and known sites
    └── 01-Raw_data/         # example paired FASTQ
```

## 📚 References

Resources I referred to while writing this pipeline:

- [nf-core/sarek](https://github.com/nf-core/sarek): a Nextflow pipeline for germline and somatic variant calling
- [Nextflow training](https://training.nextflow.io/latest/): official Nextflow training material
- [KennethJHan/GenomeAnalysisTutorial](https://github.com/KennethJHan/GenomeAnalysisTutorial): a Korean tutorial on building a variant calling pipeline with BWA and GATK4
