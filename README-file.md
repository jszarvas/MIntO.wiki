# MIntO v2.1.0

## Configuration files' parameters

### General settings used in most of the steps:

| Parameters     |  Value  | Description                                                                                                                                                                               |
|-------------|---|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PROJECT     | _str_  | Name of the project.                                                                                                                                                                               |
| working_dir |  _path_ | Path where MIntO will generate the output directories and files.                                                                                                                    |
| omics       | _metaG_ or _metaT_ | Type of reads used as input. **metaG** for metagenomic reads. **metaT** for metatranscriptomic reads.                                                                                                  |                                              |
| minto_dir   | _path_  | Location where MIntO was downloaded and installed.                                                                                                                                                          |
| METADATA    | _file_ | Path to the metadata file (see [Input&Output](https://github.com/arumugamlab/MIntO/wiki/Input&output)) |

### Parameters used in QC_1.smk should be included in QC_1.yaml

In the pre-processing of metaG and metaT data, the first step is the quality reads filtering. In order to keep as many sequences as possible, the raw reads are filtered first by sequencing adapters and low quality bases using **Trimmomatic**. The distribution of the cumulative reads per base position on all the trimmed by quality paired-read fastq files can be checked in:

`working_dir/output/1-trimmed/[metaG/metaT]._cumulative_read_length_cutoff.pdf`

| Parameters | Value | Description |
|------------|-------|-------------|
| raw_reads_dir              | `<path>` | Directory where the raw paired-reads are located. Each pair of reads should be grouped per sample ID in a separate directory with the corresponding sample ID name. FASTQ input files should be gzipped compressed. See [Input&Output](https://github.com/arumugamlab/MIntO/wiki/Input&output)|
| MULTIPLEX_TECH        | _str_ | Adapter type for creating custom adapter list, fx. `TruSeq` |
| TRIMMOMATIC_adaptors       | `<file>`, _Quality_ or _Skip_ | **\<file\>** : Use this sequence adapters fasta file as input to **Trimmomatic**. <br /> **Quality** : Perform only quality trimming. <br /> **Skip** : Do not run **Trimmomatic**. <br /><br />See `configuration` directory for example files for Illumina's `TruSeq` and MGI's `MGIEasy` library preparation. |
| TRIMMOMATIC_palindrome  | `<file>` or empty| **\<file\>** : Use this file containing the names of adapter sequences in the adapter file above, which should be used in the palindrome mode of Trimmomatic. <br/><br/> See `configuration` directory for example file for Illumina's `TruSeq` library preparation. |
| TRIMMOMATIC_index_barcodes | `<file>`, _Infer_ | **\<file\>** : Use this file containing index barcodes for all samples. <br/> **Infer** : Infer index barcodes by selecting the most abundant index in the first 10,000 headers of the raw fastq files. Fastq headers are expected to be in the following format in the forward reads: <br/> `@<read-id-without-spaces> 1:N:0:GCTCGATT+GGTAGATC` |
| TRIMMOMATIC_simple_clip_threshold | _int_ [default: `10`] | Minimum score threshold for simple-clip mode of **Trimmomatic** |
| TRIMMOMATIC_threads        | _int_ | Number of threads used to run **Trimmomatic**. |
| TRIMMOMATIC_memory         | _int_ | Memory in GB used by **Trimmomatic** (total usage, not per thread). |
| perc_remaining_reads       | _int_ [default: `95`] | The _MINLEN_ parameter in **Trimmomatic** (used in QC_2.smk) is used to remove the reads that are too short. This cutoff is estimated as the maximum length above which a predefined percentage of the reads from the previous step are retained. If the estimated read length cutoff is below _50bp_, trimmomatic will use 50bp as the minimum sequence length. |
| ILLUMINA_suffix | _list_ | List of custom fastq suffixes, fx. `_` |
| ILLUMINA | _list_ | List of sample IDs. The names should match with the sample directories in the _raw_reads_dir_ parameter. |

> [Here](https://github.com/arumugamlab/MIntO/wiki/MIntO-Tutorial#step1-quality-control---part-1) you can see how ILLUMINA list should look like and a completed [QC_1.yaml](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/QC_1.yaml).

`QC_1.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/QC_1.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile <PathToMIntO>/MIntO/configuration/QC_1.yaml --conda-prefix <PathToMIntO>/conda_env 

### Parameters used in QC_2.smk should be included in QC_2.yaml
In the pre-processing of metaG and metaT data, the second step is the read length filtering. In order to keep as many sequences as possible, the raw reads are filtered by read length using **Trimmomatic** and the _MINLEN_ parameter calculated in `QC_1.smk`. 
**metaG** high-quality filtered reads can be profiled by **MetaPhlAn** or **mOTUs**. To explore the similarities and dissimilarities of the data, the relative abundance of the species composition is used to generate two outputs: (1) the [15 most abundant genera](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/metaG.motus_rel.3.0.3.Top15genera.pdf) across the samples, and (2) a principal-coordinate analysis (PCoA) using Bray Curtis distance generated in this directory:
`working_dir/output/6-taxa_profile/`  
For a completely data-driven comparison, samples are compared using **sourmash** sketches, with output plots in `working_dir/output/6-1-smash/`

MIntO generates the required configuration file at `working_dir/[metaG/metaT]/QC_2.yaml`

#### Pre-processing - read length filtering.
> Filter sequences by read length

| Parameters          |  Value   | Description                                                                                                                           |
|---------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------|
| READ_minlen  | _int_    | It is automatically filled. Notice that changing this parameter will affect the already established _perc_remaining_reads_ in `QC_1.yaml` |

#### Pre-processing - host genome filtering.
>BWA maps reads to the host genome and the mapped reads are excluded from the FASTQ files by  mseqtools.

| Parameters       | Value  | Description                           |
|------------------|--------|---------------------------------------|
| PATH_host_genome | _path_ | Path to the directory where host genome FASTA file is located.|
| NAME_host_genome | _str_  | File name of the host genome FASTA file. |
| NBWA_index_host_memory | _int_  | Memory in GB used by **BWA** to index the host genome.|
| BWA_host_threads | _int_  | Number of threads used by **BWA**.        |
| BWA_host_memory  | _int_  | Memory in GB used by **BWA** (total usage, not per thread). |

#### Assembly-free taxonomy profiling. 

| Parameters    |             Value                   | Description |
|---------------|-------------------------------------|-------------|
| TAXA_threads  | _int_                               | Number of threads used by the profiling tool. |
| TAXA_memory   | _int_                               | Memory (in GB) used by the profiling tool (total usage, not per thread) |
| TAXA_profiler | `metaphlan`, `motus_rel`, `motus_raw` | High-quality filtered reads will be profiled by default with **MetaPhlAn** (`metaphlan`). <br />An alternative tool is **mOTUs** in two different modes: relative abundance (`motus_rel`) or absolute abundance (`motus_raw`). <br/>Comma-separated list of multiple profilers can be used. E.g. `metaphlan,motus_rel`|
| metaphlan_version   | _str_                               | Version number of MetaPhlAn software |
| motus_version   | _str_                               | Version number of mOTUs software |

#### K-mer based comparison

| Parameters    |             Value                   | Description |
|---------------|-------------------------------------|-------------|
| SOURMASH_min_abund  | _int_                               | Minimum count of each k-mer for filtering. |
| SOURMASH_max_abund   | _int_                               | Maximum count of each k-mer for filtering.|
| SOURMASH_max_abund   | _float_                               | Dissimilarity cutoff for subclusters via hierarchical clustering. |

#### Plotting taxonomy profiling results.

> When `omics: metaG`, in `working_dir/metaG/QC_2.yaml`, the following settings can use variable/columns in the metadata file to enhance plot outputs.

| Parameters   |  Value  | Description                                                                                                                                                                                                  |
|--------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MAIN_factor  |  _str_  | Required variable/column in the metadata file to be used as the main factor of analysis. In visualization, different values for this variable will be shown in different colors. |
| PLOT_factor2 |  _str_  | Optional variable/column in the metadata file to be used as the secondary factor of analysis. In visualization different values for this variable will be shown in different shapes. |
| PLOT_time    |  _str_  | Optional variable/column in the metadata file to be used as the time factor if this is longitudinal data. Alpha-diversity plots can be shown with time as x-axis and beta-diversity plots can mark time as label. |

#### Depleting ribosomal RNA reads.

> When `omics: metaT`, in `working_dir/metaT/QC_2.yaml`

| Parameters        |   Value     | Description                                                                       |
|-------------------|--------|-----------------------------------------------------------------------------------|
| sortmeRNA_threads | _int_  | Number of threads used by **sortMeRNA**.                                              |
| sortmeRNA_memory  | _int_  | Memory in GB used by **sortMeRNA** (total usage, not per thread) |
| sortmeRNA_db      | _path_ | Location where the **SortMeRNA** rRNA database has been downloaded          |
| sortmeRNA_db_idx  | _path_ | Path to the indexed rRNA database. If the rRNA database is not indexed, point to the location where MIntO will output the indexed **SortMeRNA** rRNA database database |


`QC_2.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/QC_2.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/<omics>/QC_2.yaml --conda-prefix <PathToMIntO>/conda_env 


### Parameters used in assembly.smk should be included in assembly.yaml

MIntO approach to reconstruct MAGs from high-quality host-free reads exploits **metaG** _individual assembly_ of samples as well as _co-assembly_ of pre-defined sample groups followed by _binning preparation_ and _contig binning_. 

The assembly can be as input _short-reads_, _long-reads_ or a combination of both (_hybrid_).

MIntO generates the required configuration file in `working_dir/[metaG/metaT]/assembly.yaml`

#### MetaSPAdes settings.
> Individual assembly of _short-reads_ or _hybrid_ reads.

| Parameters                |         Value                   | Description                                                                                                             |
|---------------------------|----------------------------|-------------------------------------------------------------------------------------------------------------------------|
| METASPADES_qoffset        | _33_ or _64_ [default: `auto`] | PHRED quality offset in the input reads (`33` or `64`)                                                                      |
| METASPADES_threads        | _int_                      | Number of threads used by **MetaSPADES**                                                                                    |
| METASPADES_memory         | _int_                      | Number of GBs per thread used by **MetaSPADES**                                                                             |
| METASPADES_hybrid_max_k   | _int_    | Maximum k-mer size (must be odd and less than 128). The minimum is set to 21. Option when running hybrid assembly.      |
| METASPADES_illumina_max_k | _int_    | Maximum k-mer size (must be odd and less than 128). The minimum is set to 21. Option when running short-reads assembly. |

##### MEGAHIT settings.
> _Co-assembly_.

| Parameters      |               Value             | Description |
|-----------------|---------------------------------|-------------|
| MEGAHIT_threads | _int_ [default:`32`]            | Number of threads used by **MEGAHIT**. |
| MEGAHIT_memory  | _int_ [default:`10`]            | Total used memory by **MEGAHIT** is not given here but calculated to be 10Gb per sample in the coassembly. Default parameter is _10_ for metaG samples with 10M reads, at maximum it requests 900Gb. Please make sure that there is enough RAM on the server.|
| MEGAHIT_presets |  _list_ (default:`meta-sensitive` and `meta-large`) | List of **MEGAHIT** parameters to run per co-assembly. By default **MEGAHIT** is run with two preset parameters: <br/>_meta-sensitive_: '--min-count 1 --k-list 21,29,39,49,...,129,141'<br/> _meta-large_: '--k-min 27 --k-max 127 --k-step 10'. <br/>For more details, please check **MEGAHIT** manual. |
| MEGAHIT_custom | _str_                            | Option for user defined --k-list |

> **Note:** Each and all `MEGAHIT_presets` and `MEGAHIT_custom` parameter will be applied to each co-assembly.


#### MetaFlye settings.
> Individual assembly of _long-reads_.

| Parameters       |         Value                        | Description     |
|------------------|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| METAFLYE_presets | _str_ [default: `tres-o3000-3x: --min-overlap 3000 --iterations 3`]       | List of **Flye** parameters to run per long-read assembly. By default **Flye** is run with one parameter: 'tres-o3000-3x: --min-overlap 3000 --iterations 3'. For more details, please check **Flye** manual.                                                                                                                                           |

> **Notes:**
> 1. Each `METAFLYE_presets` parameter will be applied to each sample.
> 2. If `METAFLYE_presets` is empty, **MetaFlye** won't be run.

#### Input data

| Parameters |       Value            | Description                                                                                                                                                                                                                                |
|------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| HYBRID   | _name: sample-definition_ | **MetaSPAdes** hybrid assembly. Each nanopore sample is in the LHS, and corresponding illumina sample(s) are in RHS (delimited by '+'). Hybrid assemblies will be performed for each combination of nanopore and illumina samples. E.g.: 'N1: I3+I4'. This will result in 2 hybrid assemblies: 'N1-I3' and 'N1-I4'.
| NANOPORE   | _list_      | List of nanopore samples that will be assembled individually using **MetaFlye**.|
| ILLUMINA   | _list_      | List of Illumina samples that will be assembled individually using **MetaSPADES**.|

#### COASSEMBLY section

| Parameters |       Value            | Description                                                                                                                                                                                                                                |
|------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| enable_COASSEMBLY | _yes_ / _no_ | Perform co-assembly |
| COASSEMBLY | _name: sample-definition_ | Illumina samples that will be co-assembled together using **MEGAHIT**. By default, MIntO will create one coassembly named `Full` where all the Illumina samples will be used. E.g.: the following definition: 'Subject1: I3+I4' will result in 1 co-assembly: 'Subject1' using I3 and I4 data. |

`assembly.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/assembly.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --use-singularity --restart-times 1 --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/metaG/assembly.yaml --conda-prefix <PathToMIntO>/conda_env 

### Parameters used in binning_preparation.smk should be included in assembly.yaml

Contigs longer than 2500bp from all the combinations of assemblies in assembly.smk are combined together in preparation for binning. **metaG** reads from individual short-read metagenomes are first mapped to this set of contigs using **BWA** aligner in paired-end mode. Sequencing depth of the contigs in each sample is estimated by `jgi_summarize_bam_contig_depths` program included in **MetaBAT2**.

#### Binning preparation settings

| Parameters  | Value | Description |
|-------------|-------|-------------------------------|
| SPADES_CONTIGS_OR_SCAFFOLDS | _contigs_ / _scaffolds_ | Whether to use contigs or scaffolds from SPAdes.|
| MIN_FASTA_LENGTH  | _int_ | Minimum length of contigs or scaffolds.|
| CONTIG_MAPPING_BATCH_SIZE  | _int_ | Number of contigs or scaffolds in a single batch.|
| EXCLUDE_ASSEMBLY_TYPES   | _list_      | Type of assemblies to exclude from binning, e.g. 'illumina_single_nanopore', 'nanopore', 'illumina_coas', 'illumina_single'.|

#### BWA settings
> Used to map reads back to the contigs.

| Parameters  | Value | Description |
|-------------|-------|-------------------------------|
| BWA_threads | _int_ | Number of threads used by **BWA**.|
| BWA_memory  | _int_ | Number of GBs per thread used by **BWA**.|
| BWA_index_memory  | _int_ | Number of GBs per thread used by **BWA** for indexing the batch.|

#### samtools settings - Used when sorting bam files

| Parameters              |    Value   | Description                               |
|-------------------------|-------|-------------------------------------------|
| SAMTOOLS_sort_threads   | _int_ | Number of threads used by **samtools**        |
| SAMTOOLS_sort_perthread_memgb | _int_ | Number of GBs per thread used by **samtools** |


`binning_preparation.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/binning_preparation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 1 --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/metaG/assembly.yaml --conda-prefix <PathToMIntO>/conda_env 

### Parameters used in mags_generation.smk should be included in mags_generation.yaml

Contig binning is then performed by executing **VAMB**. 
When it is possible, `GPU` is highly recommended in order to speed up the binning process, especially if working with a large number of samples. Bins generated by **VAMB** are split into MAGs derived from individual **metaG** samples. 
The MAGs will be checked by quality with **CheckM2** and clustered together with **CoverM**.

For each genome, a score is retrieved with the formula below.
```
assembly score = log10(longest contig length/ # contigs) + log10(N50/L50)  
genome score = completeness - 2 * contamination  
final score = 0.1 * genome score + assembly score 
```

Then for each cluster the genome with the highest score is chosen, generating a unique set of non-redundant MAGs which will be used in the next step.
Taxonomy is assigned using **PhyloPhlAn** and/or **GTDBtk**.

MIntO generates the required configuration file in `working_dir/metaG/mags_generation.yaml`

| Parameters           |     Value     | Description                                                                                                                                                                                          |
|----------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|*Common parameters*|
| MIN_FASTA_LENGTH     | _int_ [default: `2,500`]   | Minimum length of an assembled contig/scaffold sequence to be included in binning.|
| MIN_MAG_LENGTH       | _int_ [default: `500,000`]   | Minimum length of a MAG to consider.|
| BINSPLIT_CHAR       | _int_ [default: `500,000`]   | Minimum length of a MAG to consider.|
| BINNERS              | _str_    | The user can choose between: `vae256`, `vae384`, `vae512`, `vae768`, `aaey`, or `aaez`. default: `aaey`, `aaez` and `vae384`|
|*VAMB settings*|
| VAMB_THREADS         | _int_ | The user can choose the number of threads that **VAMB** should use. If the GPU is not active, we recommend using a higher number of cores, to decrease the time of binning.|
| VAMB_memory          | _int_ | number of GB to use for the memory.|
| VAMB_GPU             | _yes_/_no_ [default: no] | if **VAMB** has to use the _GPU_ or not.|
|*checkM2 settings*|
| CHECKM_BATCH_SIZE    | _int_    | Run **CheckM2** in batches of this size.|
| CHECKM_COMPLETENESS  | int    | Only genomes with a completeness higher than this will be considered in the next steps default: 90                                                                                                   |
| CHECKM_CONTAMINATION | int    | Only genomes with a contamination lower than this will be considered default: 5                                                                                                                      |
|*CoverM settings*|
| COVERM_THREADS       | _int_    | Cores to be used by **CoverM**. |
| COVERM_memory        | _int_    | memory to be used by **CheckM**.|
|*MAG scoring settings* |  
| SCORE_METHOD         | _checkm_ | This can only be checkm at the moment!|
|*MAG taxonomy settings* |
| RUN_TAXONOMY         | _yes_/_no_ [default: yes] | Run taxonomy |
| TAXONOMY_NAME    | _str_ | Software name to select taxonomy: `phylophlan`,`gtdb`|
| TAXONOMY_CPUS        | _int_    | Number of threads |
| TAXONOMY_memory      | _int_    | Number of GBs per thread |

`mags_generation.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/mags_generation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} --gres=gpu:a100:{resources.gpu} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/metaG/mags_generation.yaml --conda-prefix <PathToMIntO>/conda_env 

### Parameters used in gene_annotation.smk should be included in mapping.yaml

The `gene_annotation.smk` script can be launched if genomes are used as reference (ONLY in `genome-based` mode: retrieved MAGs or the reference genomes). First, it runs **prokka** on all genomes, followed by function annotation. There are three tools used (EggNOG-mapper, KofamScan and dbCAN) to annotate the coding genes with seven different functional databases: **EggNOG** (Yin et al. 2012; Huerta-Cepas et al. 2019), **KEGG Pathways**, **Modules** and **KOs** (Kanehisa and Goto 2000), **dbCAN modules** and **enzyme** classes (Yin et al. 2012), and **Pfam** (Mistry et al. 2021).

If `map_reference = reference_genome` (`genome-based assembly-free` mode) the user is using publicly available genomes. The nucleotide sequence (*.fna) of each reference genome should be placed into a folder. [Here](https://github.com/arumugamlab/MIntO/wiki/MIntO-Tutorial#own-reference-genomes) is an example of using reference genomes.

MIntO generates the required configuration file in `working_dir/[metaG/metaT]/mapping.yaml`

| Parameters    | Value  | Description                                                                               |
|---------------|---|-------------------------------------------------------------------------------------------|
| MINTO_MODE | `MAG`, `refgenome` or `catalog` | Select the mode that MIntO should be run depending on the input given by the user.|
| MAG_omics | `metaG` or `metaT`  | Which omics dataset to use for the annotation. |
| PATH_reference | _path_  | Point to the directory where input genomes are located in `refgenome` mode or where the gene catalouge is in `catalog` mode. |
| ANNOTATION | _list_ [`eggNOG`, `kofam` and `dbCAN`] | List the databases used to annotate the genes.|
| eggNOG_dbmem | _yes_/_no_ [default: yes] | Optional parameter to load/not load the eggNOG database into memory. |

This smk script uses between 8 and 16 threads and between 2 and 10 GB per thread. In addition, to perform the annotation, MIntO expects to have KEGG, eggNOG, Pfam and/or dbCAN databases in `{minto_dir}/data/`. Take a look at [installation&dependencies](https://github.com/arumugamlab/MIntO/wiki/Installation&Dependencies)

`gene_annotation.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/gene_annotation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/<omics>/mapping.yaml --conda-prefix <PathToMIntO>/conda_env 

### Parameters used in gene_abundance.smk should be included in mapping.yaml

The high-quality filtered (host-free for metaG and host- and rRNA-free for metaT) reads are used to generate the function profiles following several steps: **metaG** and **metaT** read alignments and read count normalization.

#### BWA-MEM2 Alignment
>Alignment of **metaG** or **metaT** reads to reference.

| Parameters              |   Value  | Description|
|-------------------------|-----|------------------------------------------------------------------------------------------------------------------------------|
| BWA_threads      | _int_ | Number of threads used by **BWA**.                                                            |
| BWA_memory       | _int_ | Number of GBs per thread used by **BWA**.                                                     |

#### Alignment filtering
> Filter BWA alignments by **msamtools**.

| Parameters              |   Value  | Description|
|-------------------------|-----|------------------------------------------------------------------------------------------------------------------------------|
| msamtools_filter_length | _int_ [default: 50] | min. length of alignment.                                                                                       |
| alignment_identity      | _int_ [default: 97]| min. sequence identity of alignment, in percentage, integer between 0 and 100. |
| MIN_mapped_reads | _int_ | Filter the aligned reads by establishing the minimum number of mapped reads to a gene. The default value of this parameter at 0, we recommend that users set this threshold to a minimum of 10 mapped reads to a gene for metagenomes with 10 million paired-end reads. |

#### Normalization approach

| Parameters              |             | Description                                                     |
|-------------------------|-------------|-----------------------------------------------------------------|
| abundance_normalization | `TPM` or `MG` | Type of abundance normalization (gene abundance or transcripts): `TPM` (Transcripts Per Kilobase Million) or `MG` (Marker Genes) |


`gene_abundance.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/gene_abundance.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/<omics>/mapping.yaml --conda-prefix <PathToMIntO>/conda_env 


### Parameters used in data_integration.smk should be included in data_integration.yaml

| Parameters              |           Value                           | Description                                                                |
|-------------------------|--------------------------------------|----------------------------------------------------------------------------|
| omics       | `metaG`, `metaT` or `metaG_metaT`| Type of reads used as input. **metaG** for metagenomic reads. **metaT** for metatranscriptomic reads. **metaG_metaT** for performing the integration of metaG and metaT reads.                                                                                                 |
| alignment_identity      | _int_  [default: 97] | min. sequence identity of alignment, in percentage, integer between 0 and 100 (**msamtools**)|
| abundance_normalization | `TPM` or `MG`                          | Type of abundance normalization (gene abundance or transcripts): `TPM` (Transcripts Per Kilobase Million) or `MG` (Marker Genes)|
| MINTO_MODE           | `MAG`, `refgenome` or `catalog`| Select the mode that MIntO should be run depending on the input given by the user. |
| MERGE_memory            | _int_ | Number of threads used to generate the gene and function profiles.         |
| MERGE_threads           | _int_ | Number of GBs per thread used  to generate the gene and function profiles. |
| ANNOTATION_file         | _path_ | Point to the file with gene annotations (ONLY when `MINTO_MODE: catalog`). Columns should correspond to type of annotation (named with annotation IDs) and rows should correspond to gene IDs.|
| ANNOTATION_ids          | _list_ | List annotation IDs used to generate function profiles. The names should match the ANNOTATION_file column names. When `map_reference: MAG` or `map_reference: refgenome`, this list corresponds to: 'eggNOG.OGs', 'eggNOG.KEGG_Pathway', 'eggNOG.KEGG_Module', 'eggNOG.KEGG_KO', 'eggNOG.PFAMs', 'kofam.KEGG_Pathway', 'kofam.KEGG_Module', 'kofam.KO', 'dbCAN.module', 'dbCAN.enzclass', 'dbCAN.subfamily', 'dbCAN.EC', 'dbCAN.eCAMI_subfamily', 'dbCAN.eCAMI_submodule'.|

`data_integration.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/data_integration.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/data_integration.yaml --conda-prefix <PathToMIntO>/conda_env 

### Visualisation and outputs
Further analyses can be done using the output files, see [Input&output](https://github.com/arumugamlab/MIntO/wiki/Input&output#2-outputs).


## Contributors

Carmen Saenz (1), Eleonora Nigro (1), Vithiagaran Gunalan (1), Manimozhiyan Arumugam (1)*

1 Novo Nordisk Foundation Center for Basic Metabolic Research, Faculty of Health and Medical Sciences, University of Copenhagen, Copenhagen, Denmark
*Correspondence: arumugam@sund.ku.dk ; Tel.: +45 35 33 75 81
