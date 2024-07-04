## Understanding MIntO workflow

MIntO (Microbiome Integrated Meta-Omics) is a highly versatile pipeline that uses `conda` environments and `snakemake` to run a combination of custom scripts and external softwares.
The structure of the pipeline is shown in **Fig. 1** below.

<p>
    <figure style="align:center; text-align:center">
        <img src="https://www.frontiersin.org/files/Articles/846922/fbinf-02-846922-HTML-r1/image_m/fbinf-02-846922-g001.jpg" width="600px" style="border:2px solid black" />
        <br />
        <figcaption>Fig. 1 - Schematic overview of MIntO pipeline (linked to figure from Saenz et al 2022).</figcaption>
        <br />
    </figure>
</p>

<br />

The analysis is broken into the following seven steps.

<dl>
<dt>Step 1. Quality control and pre-processing</dt>
<dd>Uses <tt>QC_1.smk</tt> and <tt>QC_2.smk</tt>.</dd>

<dt>Step 2. Host DNA removal and assembly-free taxonomic profiling</dt>
<dd>Uses <tt>QC_2.smk</tt>.</dd>

<dt>Step 3. Recovery of MAGs and taxonomic annotation</dt>
<dd>Uses <tt>assembly.smk</tt>, <tt>binning_preparation.smk</tt> and <tt>mags_generation.smk</tt>.<br/>
ONLY run in <i>genome-based assembly-dependent</i> mode.</dd>

<dt>Step 4. Gene prediction and functional annotation of MAGs</dt>
<dd>Uses <tt>gene_annotation.smk</tt>.<br/>
ONLY run in <i>genome-based</i> modes.</dd>

<dt>Step 5. Alignment and normalization</dt>
<dd>Uses <tt>gene_abundance.smk</tt>.<br/>
A. <i>genome-based</i> mode: read alignment to recovered MAG or publicly available genomes.<br/>
B. <i>gene-based</i> mode: read alignment to gene catalog</dd>

<dt>Step 6. Integration: Gene and functional profiling</dt>
<dd>Uses <tt>data_integration.smk</tt>.<br/>
<i>Assembly-dependent</i> or <i>assembly-free</i> modes</dd>

<dt>Step 7. Visualization and reporting</dt>
<dd>Uses <tt>data_integration.smk</tt>.<br/>
  
## MIntO uses configuration files to specify data and parameters but also to communicate between steps

MIntO requires a configuration file (yaml format) as an input which includes several parameters used in each step by `Snakemake` (e.g. location of MIntO installation, metadata file, type of omics analysis, the number of available threads, memory limit for software). 
Each configuration file is generated when running the previous step's `Snakemake` script. 

Based on the values for `working_dir` (the base directory for the study) and `omics` (the omic type used for the current run) in the current script's configuration file, the next script's configuration files are generated in the `<working_dir>/<omics>` directory. Only the last configuration file `data_integration.yaml`, required to run `data_integration.smk` will be created in the `<working_dir>` directory, because it uses both metagenomics (metaG) and metatranscriptomics (metaT) outputs from the previous runs. 

Most fields in the configuration file are filled out by MIntO using default values or using values passed on from previous steps. The remaining missing values the user should check and provide the correct parameters and required paths relevant for the next step.

You can see MIntO as a pipeline that is built to clearly show you the way: 
> only when a step is finished without errors, the configuration file for the next step will be created. Then the user can fill out the required configuration file to launch the next step.

---
**PRECIOUS TIP:**
Having separate `yaml` files and `Snakemake` scripts for running the pipeline is useful. For example, when the user already has high-quality reads, `assembly.smk` or `gene abundance.smk` can be directly launched, skipping the first steps of the pipeline. 
**Depending on user's preference and available data, MIntO can be used in different ways!** 

## MIntO can run in 3 different modes

The modular design of MIntO enables the user to run the pipeline using 3 available modes based on the input data and the experiment design.

All three modes require inputs that are metagenomic and/or metatranscriptomic raw reads. The user should also fill in the `snakemake` configuration file for `QC_1.smk`. See example in the [tutorial](https://github.com/arumugamlab/MIntO/wiki/MIntO-Tutorial#31-step1-quality-control---part-1-qc_1).

- **_Genome-based assembly-dependent_** mode generates *de novo* MAGs from given data, annotates these genomes and profiles each sample for species, gene and/or functional abundances using them.
- **_Genome-based assembly-free_** mode takes user-provided genomes, annotates these genomes, and profiles each sample for species, gene and/or functional abundances using them. The user should provide the reference genomes as fasta files.
- **_Gene-catalog-based assembly-free_** mode takes a user-provided gene catalog. The user should provide a multi fasta file with the nucleotide sequences of the genes.

Between the three modes, the pipeline workflow differs in including assembly and binning for the assembly-dependent mode, and skipping these for the assmebly-free ones. The gene prediction and functional annotation step is either run using the recovered MAGs or the user-provided reference genomes. At last, the read alignment is performed against recovered MAGs, user-provided reference genomes or gene-cataloge.

**1. Table:** MIntO modules to run for metaG
<table>
	<tr>
		<td><strong>Snakemake script</strong></td>
		<td><strong>Config yaml</strong></td>
		<td><strong>Genome-based assembly-dependent</strong><br>"MAG"</td>
		<td><strong>Genome-based assembly-free</strong><br>"refgenome"</td>
		<td><strong>Gene-catalog-based assembly-free</strong><br>"catalog"</td>
	</tr>
	<tr>
		<td>QC_0.smk / QC_1.smk</td>
		<td>QC_0.yaml / QC_1.yaml</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
	</tr>
	<tr>
		<td>QC_2.smk</td>
		<td>QC_2.yaml</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
	</tr>
	<tr>
		<td>assembly.smk,<br>binning_preparation.smk,<br>mags_generation.smk</td>
		<td>assembly.yaml,<br>assembly.yaml,<br>mags_generation.yaml</td>
		<td>X,<br>X,<br>X</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td>gene_annotation.smk</td>
		<td>mapping.yaml</td>
		<td>X</td>
		<td>X</td>
		<td>-</td>
	</tr>
    <tr>
		<td>gene_abundance.smk</td>
		<td>mapping.yaml</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
	</tr>
    <tr>
		<td>data_integration.smk</td>
		<td>data_integration.yaml</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
	</tr>
</table>
