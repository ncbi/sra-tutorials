# Search, Download, and Analyze SRA Data

These Jupyter-based demos introduce tools for working with public data from the Sequence Read Archive (SRA).

The core workflow shows how to move from finding relevant SRA records, to retrieving sequence data, to checking what is in it, to performing a downstream RNA-seq analysis. Two additional demos show how to find RNA-seq gene-count records at scale using cloud SQL services (BigQuery and Athena).

> **Note**
> These exercises are provided as `.ipynb` notebooks and are designed for a Jupyter environment. The commands and examples can also be adapted for scripts or run directly in a terminal. Notebook 04 is written for a fresh environment such as Google Colab (see its setup section).

By completing these exercises, you should have a better understanding of how these tools fit together and how they can support practical work with public sequencing data.

---

## Demos

| # | Notebook | Tool | Needs an account? |
|---|----------|------|-------------------|
| 1 | [01 - Efficient SRA Metadata Queries with DuckDB](01%20-%20Efficient%20SRA%20Metadata%20Queries%20with%20DuckDB.ipynb) | DuckDB | No |
| 2 | [02 - SRA Toolkit Essentials](02%20-%20SRA%20Toolkit%20Essentials.ipynb) | SRA Toolkit | No |
| 3 | [03 - Taxonomy Screening with STAT](03%20-%20Taxonomy%20Screening%20with%20STAT.ipynb) | STAT, sra-human-scrubber | No |
| 4 | [04 - RNASeq gene counts for DGE analysis](04%20-%20RNASeq%20gene%20counts%20for%20DGE%20analysis.ipynb) | Entrez Direct, PyDESeq2 | No |
| 5 | [05 - Using BigQuery to find relevant RNASeq Gene Feature Counts records](05%20-%20Using%20BigQuery%20to%20find%20relevant%20RNASeq%20Gene%20Feature%20Counts%20records.ipynb) | Google BigQuery | Google Cloud |
| 6 | [06 - Using Athena to find relevant RNASeq Gene Feature Counts records](06%20-%20Using%20Athena%20to%20find%20relevant%20RNASeq%20Gene%20Feature%20Counts%20records.ipynb) | Amazon Athena | AWS |

### 1. DuckDB

Use [DuckDB](https://duckdb.org/) to search and filter large SRA metadata files with SQL, directly from the free [SRA metadata S3 bucket](https://registry.opendata.aws/ncbi-sra/). This reduces memory use, data download, and compute cost, and requires no database server or cloud account.

- Query SRA metadata using SQL
- Discover which metadata fields are available and explore their values before filtering
- Search sample attributes
- Identify SRA run accessions for downstream analysis

### 2. SRA Toolkit

Install and use the [SRA Toolkit](https://github.com/ncbi/sra-tools) to retrieve sequence data. Includes macOS/Linux (manual and Homebrew) and Windows installation instructions.

- Install, configure, and test the toolkit
- Inspect an SRA accession
- Download data with `prefetch`
- Convert downloaded data into FASTQ files with `fasterq-dump`

### 3. SRA Taxonomy Analysis Tool

Explore sample taxonomy using the [SRA Taxonomy Analysis Tool (STAT)](https://www.ncbi.nlm.nih.gov/sra/docs/sra-taxonomy-analysis-tool/) to perform a small taxonomy-based analysis.

- Build the minimal STAT tools and align a FASTA to a k-mer database
- Summarize sequence content using k-mer-based taxonomic information
- Screen for and remove human reads from a FASTQ file with `sra-human-scrubber`

### 4. RNA-seq gene counts and differential expression

Use NCBI's precomputed RNA-seq gene-count files (human and mouse) to compare gene expression between two conditions without downloading raw reads or running alignment and quantification yourself.

- Start from an SRA study accession and define control and treatment groups
- Link Run accessions to BioSample records and extract treatment information
- Retrieve gene-count TSV files from the public `sra-rnaseq-analysis` bucket
- Build a count matrix and sample table, then run differential expression with [PyDESeq2](https://github.com/owkin/PyDESeq2)

The workflow that generates the gene-count files is available at [ncbi/rnaseq_gene_counts](https://github.com/ncbi/rnaseq_gene_counts).

### 5. BigQuery

Use [Google BigQuery](https://www.ncbi.nlm.nih.gov/sra/docs/sra-bigquery/) and the `nih-sra-datastore.sra` public dataset to find RNA-seq analysis results.

- Select runs by metadata such as BioProject and assay type
- Retrieve the locations of gene-count TSV files
- Reshape feature-count attributes and QC metrics into columns or JSON

Requires a Google Cloud project and credentials.

### 6. Athena

Do the same kind of query on AWS using [Amazon Athena](https://www.ncbi.nlm.nih.gov/sra/docs/sra-athena/) with `boto3` and `awswrangler`.

- Create an Athena database and the `metadata` and `analysis` tables over the public SRA data
- Select runs by BioProject and assay type
- Retrieve gene-count file locations and reshape attributes and QC metrics

Requires an AWS account and role with the appropriate permissions (use the `us-east-1` region).
