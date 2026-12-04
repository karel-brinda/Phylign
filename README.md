# Phylign – alignment to all pre-2019 bacteria

<p>
<a href="https://brinda.eu/mof">
    <img src="docs/logo_wbg.svg" align="left" style="width:100px;" />
</a>
Alignment to
<a href="https://doi.org/10.1371/journal.pbio.3001421">all pre-2019 bacteria from ENA</a>
on standard desktop and laptops computers.
Phylign uses
<a href="https://brinda.eu/mof">
phylogenetically compressed assemblies and their <i>k</i>-mer
indexes</a>
to align batches of queries to them by
<a href="https://github.com/lh3/minimap2">Minimap 2</a>,
all within only several hours.
</p><br/>

[![Info](https://img.shields.io/badge/Project-Info-blue)](https://brinda.eu/mof)
[![Paper DOI](https://img.shields.io/badge/paper-10.1038%2Fs41592--025--02625--2-14dc3d.svg)](https://www.nature.com/articles/s41592-025-02625-2)
[![GitHub release](https://img.shields.io/github/release/karel-brinda/phylign.svg)](https://github.com/karel-brinda/phylign/releases/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.10828248.svg)](https://doi.org/10.5281/zenodo.10828248)
[![CI Tests](https://github.com/karel-brinda/phylign/actions/workflows/ci.yaml/badge.svg)](https://github.com/karel-brinda/phylign/actions/)

<h2>Contents</h2>

<!-- vim-markdown-toc GFM -->

* [1. Introduction](#1-introduction)
  * [Citation](#citation)
* [2. Requirements](#2-requirements)
  * [2a) Hardware](#2a-hardware)
  * [2b) Dependencies](#2b-dependencies)
* [3. Installation](#3-installation)
  * [3a) Step 1: Install dependencies](#3a-step-1-install-dependencies)
  * [3b) Step 2: Clone the repository](#3b-step-2-clone-the-repository)
  * [3c) Step 3: Run a simple test](#3c-step-3-run-a-simple-test)
  * [3d) Step 4: Download the database](#3d-step-4-download-the-database)
* [4. Usage](#4-usage)
  * [4a) Step 1: Copy or symlink your queries](#4a-step-1-copy-or-symlink-your-queries)
  * [4b) Step 2: Adjust configuration](#4b-step-2-adjust-configuration)
  * [4c) Step 3: Clean up intermediate files](#4c-step-3-clean-up-intermediate-files)
  * [4d) Step 4: Run the pipeline](#4d-step-4-run-the-pipeline)
  * [4e) Step 5: Analyze your results](#4e-step-5-analyze-your-results)
* [5. Additional information](#5-additional-information)
  * [5a) List of workflow commands](#5a-list-of-workflow-commands)
  * [5b) Directories](#5b-directories)
  * [5c) File formats](#5c-file-formats)
  * [5d) Running on a cluster](#5d-running-on-a-cluster)
  * [5e) Known limitations](#5e-known-limitations)
* [6. License](#6-license)
* [7. Contacts](#7-contacts)

<!-- vim-markdown-toc -->


## 1. Introduction

The central idea behind Phylign, enabling alignment locally at such a large
scale, is [**phylogenetic compression**](https://brinda.eu/mof)
([paper](https://www.nature.com/articles/s41592-025-02625-2)) - a technique based on
using estimated evolutionary history to guide compression and search of large
genome collections using existing algorithms and data structures.

In short, input data are reorganized according to the topology of the estimated
phylogenies, which makes data highly locally compressible even using basic
techniques. Existing software packages for compression, indexing, and search
- in this case [XZ](https://tukaani.org/xz/),
[COBS](https://github.com/iqbal-lab-org/cobs), and
[Minimap2](https://github.com/lh3/minimap2) - are then used as low-level tools.
The resulting performance gains come from a wide range of benefits of
phylogenetic compression, including easy parallelization, small memory
requirements, small database size, better memory locality, and better branch
prediction.

For more information about phylogenetic compression and the implementation
details of Phylign, see the [corresponding
paper](https://www.nature.com/articles/s41592-025-02625-2) (including its
supplementary information) and visit the [associated website](https://brinda.eu/mof).


### Citation

> K. Břinda, L. Lima, S. Pignotti, N. Quinones-Olvera, K. Salikhov, R. Chikhi, G. Kucherov, Z. Iqbal, and M. Baym. **[Efficient and robust search of microbial genomes via phylogenetic compression](https://www.nature.com/articles/s41592-025-02625-2).** *Nature Methods* 22, 692–697 (2025). https://doi.org/10.1038/s41592-025-02625-2 ([PDF](https://www.nature.com/articles/s41592-025-02625-2.pdf))

```bibtex
@article {PhylogeneticCompression,
   author  = {Karel B{\v r}inda and Leandro Lima and Simone Pignotti
               and Natalia Quinones-Olvera and Kamil Salikhov and Rayan Chikhi
               and Gregory Kucherov and Zamin Iqbal and Michael Baym},
   title   = {Efficient and robust search of microbial genomes via phylogenetic compression},
   journal = {Nature Methods},
   volume  = {22},
   pages   = {692--697},
   year    = {2025},
   doi     = {10.1038/s41592-025-02625-2},
   url     = {https://www.nature.com/articles/s41592-025-02625-2}
}
```


## 2. Requirements

### 2a) Hardware

Phylign requires a standard desktop or laptop computer with an \*nix system,
and it can also run on a cluster. The minimal hardware requirements are **12 GB
RAM** and approximately **120 GB of disk space** (102 GB for the database and
a margin for intermediate files).


### 2b) Dependencies

Phylign is implemented as a [Snakemake](https://snakemake.github.io)
pipeline, using the Conda system to manage non-standard dependencies. Ensure
you have [Conda](https://docs.conda.io/en/latest/miniconda.html) installed with
the following packages:

* [GNU Time](https://www.gnu.org/software/time/) (on Linux present by default; on OS X, install with `brew install gnu-time`).
* [Python](https://www.python.org/) (>=3.7)
* [Snakemake](https://snakemake.github.io) (>=6.2.0)
* [Mamba](https://mamba.readthedocs.io/) (>= 0.20.0) - optional, but recommended

Additionally, Phylign uses standard Unix tools like
[GNU Make](https://www.gnu.org/software/make/),
[cURL](https://curl.se/),
[XZ Utils](https://tukaani.org/xz/), and
[GNU Gzip](https://www.gnu.org/software/gzip/).
These tools are typically included in standard \*nix installations. However, in
minimal setups (e.g., virtualization, continuous integration), you might need
to install them using the corresponding package managers.


## 3. Installation

### 3a) Step 1: Install dependencies

Make sure you have Conda and GNU Time installed. On Linux:

```bash
sudo apt-get install conda
```

On OS X (using Homebrew):

```bash
brew install conda
brew install gnu-time
```

Install Python (>=3.7), Snakemake (>=6.2.0), and Mamba (optional but
recommended) using Conda:

```bash
conda install -y -c bioconda -c conda-forge \
    "python>=3.7" "snakemake>=6.2.0" "mamba>=0.20.0"
```


### 3b) Step 2: Clone the repository

Clone the Phylign repository from GitHub and navigate into the directory:

```bash
 git clone https://github.com/karel-brinda/phylign
 cd phylign
```


### 3c) Step 3: Run a simple test

Run the following command to ensure the pipeline works for sample queries and
3 batches (this will also install all additional dependencies using Conda):

```bash
make test
```

Make sure the test returns 0 (success) and that you see the expected output
message:

```bash
 Success! Test run produced the expected output.
```


### 3d) Step 4: Download the database

Download all phylogenetically compressed assemblies and COBS *k*-mer indexes
for the [661k-HQ collection](https://doi.org/10.1371/journal.pbio.3001421) by:

```bash
make download
```

The downloaded files will be located in the `asms/` and `cobs/` directories.


*Notes:*
* The compressed assemblies comprise *all* the genomes from the 661k
  collection.The COBS indexes comprise only those genomes that passed quality
  control.


## 4. Usage

### 4a) Step 1: Copy or symlink your queries

Remove the default test files or your old files in the `input/` directory and
copy or symlink (recommended) your query files. The supported input formats are
FASTA and FASTQ, possibly gzipped. All query files will be preprocessed and
merged together.

*Notes:*
* All query names have to be unique among all query files.
* Queries should not contain non-ACGT characters. All non-`ACGT` characters in your query sequences will be translated to `A`.


### 4b) Step 2: Adjust configuration

Edit the [`config.yaml`](config.yaml) file for your desired search. All
available options are documented directly there.

### 4c) Step 3: Clean up intermediate files

Run `make clean` to clean intermediate files from the previous runs. This
includes COBS matching files, alignment files, and various reports.

### 4d) Step 4: Run the pipeline

Simply run `make`, which will execute Snakemake with the corresponding
parameters. If you want to run the pipeline step by step, run `make match`
followed by `make map`.


>    **Optional** 
>    replace `make match` with `make label` (running `make label` right after `make match` will also work).
>    This will use the outputs from `make match` to generate the labels (at species taxonomic level) of the matches.
>    The labels are saved here: `intermediate/04_filter/labels`, and there you will find
>    * CSV: in each row the first element is the query-id,
          the other values correspond to the labels of the filtered 
          `intermediate/04_filter/{name}.fa`, in the same order.
>    * json: keys are the filenames of files in `input/` (without extension), 
          for each filename, a list with the id of its sequences.
>    * txt: consensus labels for each input file (majority vote among all labels from its sequences)
### 4e) Step 5: Analyze your results

Check the output files in `output/` (for more info about formats, see
[5c) File formats](#5c-file-formats)).

If the results do not correspond to what you expected and you need to re-adjust
your search parameters, go to Step 2. If only the mapping part is affected by
the changes, you proceed more rapidly by manually removing the files in
`intermediate/05_map` and `output/` and running directly `make map`.


## 5. Additional information

### 5a) List of workflow commands

Phylign is executed via [GNU Make](https://www.gnu.org/software/make/),
which handles all parameters and passes them to Snakemake.

Here's a list of all implemented commands (to be executed as `make {command}`):


```bash
####################
# General commands #
####################
   all                Run everything (the default rule)
   test               Quick test using 3 batches
   help               Print help messages
   clean              Clean intermediate search files
   cleanall           Clean all generated and downloaded files
##################
# Pipeline steps #
##################
   conda              Create the conda environments
   download           Download the assemblies and COBS indexes
   download_asms      Download only the assemblies
   download_cobs      Download only the COBS indexes
   match              Match queries using COBS (queries -> candidates)
   label              Label queries using labels from candidates (candidates -> labels) ** [new] **
   map                Map candidates to assemblies (candidates -> alignments)
#############
# Reporting #
#############
   config             Print configuration without comments
   report             Generate Snakemake report
###########
# Cluster #
###########
   cluster_slurm      Submit to a SLURM cluster
   cluster_lsf        Submit to LSF cluster
   cluster_lsf_test   Submit the test pipeline to LSF cluster
##################
# For developers #
##################
   format             Reformat Python and Snakemake files
   checkformat        Check source code format
```

*Note:* `make format` requires
[YAPF](https://github.com/google/yapf) and
[Snakefmt](https://github.com/snakemake/snakefmt), which can be installed by
`conda install -c conda-forge -c bioconda yapf snakefmt`.


### 5b) Directories

* `asms/`, `cobs/` Downloaded assemblies and COBS indexes
* `input/` Queries, to be provided within one or more FASTA/FASTQ files,
  possibly gzipped (`.fa`)
* `intermediate/` Intermediate files
   * `00_queries_preprocessed/` Preprocessed queries
   * `01_queries_merged/` Merged queries
   * `02_cobs_decompressed/` Decompressed COBS indexes (temporary, used only in
     the disk mode is used)
   * `03_match/` COBS matches
   * `04_filter/` Filtered candidates
     * `labels/` Labels of the filtered candidates by query.
   * `05_map/` Minimap2 alignments
* `logs/` Logs and benchmarks
* `output/` The resulting files (in a headerless SAM format)



### 5c) File formats

**Input files:** FASTA or FASTQ files possibly compressed by gzipped. The files
are searched in the `input/` directory, as files with the following suffixes:
`.fa`, `.fasta`, `.fna`, `.fq`, `.fastq` (possibly with `.gz` at the end).

**Output files:**

* `output/{name}.sam_summary.gz`: output alignments in a headerless SAM format
* `output/{name}.sam_summary.stats`: statistics about your computed alignments
  in TSV

SAM headers are omitted as all search experiments
generate hits across large numbers of assemblies (many
of them being spurious). As a result, SAM headers then
dominate the outputs. Nevertheless, we note that, in
principle, the SAM headers can always be recreated from the
FASTA files in `asms/`, although this functionality is not
currently implemented.


### 5d) Running on a cluster

Running on a cluster is much faster as the jobs produced by this pipeline are
quite light and usually start running as soon as they are scheduled.

**For LSF clusters:**

1. Test if the pipeline is working on a LSF cluster: `make cluster_lsf_test`;
2. Configure you queries and run the full pipeline: `make cluster_lsf`;


### 5e) Known limitations

* **Swapping if the number of queries too high.** If the number of queries is
  too high (e.g., 10M Illumina reads), the auxiliary Python scripts start to
  use too much memory, which may result in swapping. Try to keep the number of
  queries moderate and ideally their names short.
* **No support for ambiguous characters in queries.** Queries are expected to
  be over the ACGT alphabet. All non-ACGT characters in queries are first
  converted to A.
* **Too many reported hits.** When queries have too many equally good hits in
  the database, even if the threshold on the maximum number of hits is chosen
  low – for instance 10 – the program will take top 10 + ties, which can be
  a huge number (especially for short sequences).


## 6. License

[MIT](https://github.com/karel-brinda/phylign/blob/master/LICENSE)



## 7. Contacts

* [Karel Brinda](https://brinda.eu) \<karel.brinda@inria.fr\>
* [Leandro Lima](https://github.com/leoisl) \<leandro@ebi.ac.uk\>
