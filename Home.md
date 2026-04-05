## Project Goals 

Original article goal: collect insights on heat tolerance mechanism and genes involved of m.japonicum

Produce a high-quality draft genome assembly of Niphotrichum japonicum using Nanopore long reads and Flye, followed by polishing with NextPolish and Pilon, and validate completeness with BUSCO and QUAST.

Generate a de novo transcriptome assembly from RNA-seq data using Trinity to support gene annotation and validate expressed genes.

Predict and functionally annotate protein-coding genes using BRAKER2 with RNA-seq evidence and proteome homology, supported by repeat masking with RepeatMasker.

Perform differential expression analysis on RNA-seq data from heat stress time course using STAR alignment, HTSeq counting, and DESeq2.

Conduct optional pathway enrichment analysis on differentially expressed genes using GO and KEGG databases (via ortholog mapping) to identify heat stress response mechanisms.


- Type of sample
[CRA011577](https://ngdc.cncb.ac.cn/gsa/browse/CRA011577)	The RNA clean reads of Niphotrichum japonicum
[CRA011557](https://ngdc.cncb.ac.cn/gsa/browse/CRA011557)	The Hi-C clean reads of Niphotrichum japonicum
[CRA011558](https://ngdc.cncb.ac.cn/gsa/browse/CRA011558)	The Nanopore raw reads of Niphotrichum japonicum
[CRA011555](https://ngdc.cncb.ac.cn/gsa/browse/CRA011555)	The Illumina clean reads of Niphotrichum japonicum
- Type of data

## Needed Data (from the Article)

| Sample Type | Data Type | Description | Source in Article |
|:------------|:----------|:------------|:------------------|
| **Gametophyte tissue** | DNA (Illumina short-read) | 120.08 Gb, 150 bp paired-end for genome survey and polishing | "Materials and methods: DNA sequencing" |
| **Gametophyte tissue** | DNA (Nanopore long-read) | 79.16 Gb for de novo assembly | "Materials and methods: DNA sequencing" |
| **Gametophyte tissue** | RNA (Illumina RNA-seq) | 15 samples: control (20°C) + 4 heat stress time points (1h, 3h, 6h, 12h at 42°C), 3 biological replicates each | "Materials and methods: Heat stress experiments" |
| **Reference Data** | 7 embryophyte proteomes | *A. thaliana*, *A. filiculoides*, *M. polymorpha*, *O. sativa*, *P. patens*, *S. cucullata*, *S. moellendorffii* for BRAKER2 training | "Materials and methods: Gene annotation" |
| **Reference Data** | Repeat libraries | Repbase v21.01 + de novo repeat libraries for RepeatMasker | "Materials and methods: Repeat annotation" |


## Proposed Workflow

Neede tools:

*TBD*

<details closed>
<summary>pipelines workflow </summary>

```mermaid

flowchart TD
    A1[Illumina NovaSeq<br>Short Reads] --> B1
    A2[Nanopore PromethION<br>Long Reads] --> B5
    A4[Illumina NovaSeq<br>RNA-seq Reads] --> C2
    B8 --> A5[GCE<br>K-mer Analysis]
    A6[Repeat Libraries] --> D1
    A7[7 Embryophytes<br>Proteome sequences] --> D2
    B8--> A10[Final Assembly<br>Only 3d Chromosome]

    subgraph B [DNA Sequencing & Genome Assembly]
        B1[FastQC<br>Quality Control] --> B2[Trimmomatic<br>Quality Filtering]
        B2--> B3[FastQC<br>Quality Control over cleaned reads]
        B3 --> B7
        B5[QC and trimming<br>Filtlong or NanoFilt]  --> B6
        B6[Flye<br>De Novo Assembly] --> B7[NextPolish<br>Polishing]
        B7 --> B8[Assembly quality<br>Busco, Quast and BCFtools]
    end

    subgraph C [RNA Sequencing & Transcriptomics]
        C2[Trimmomatic<br>Quality Filtering] --> C3[Trinity<br>De Novo Assembly / Unigenes]
        C3 --> C4[STAR<br>RNA Alignment]
        C4 --> C5[HTSeq<br>Feature Counts Matrix]
        C5 --> C6[DESeq2<br>Differential Expression Analysis]
    end

    subgraph D [Genome Annotation]
        D1[Repeat Annotation<br>RepeatMasker] --> D2
        D2[Gene Prediction<br>BRAKER2] --> D3[Functional Annotation<br>eggNOG-mapper]
    end

    A10 --> D1
    C4  --> D2
    C6 --> A9[Expression Matrix]
    A9 --> A20[Optional: KEGG & GO<br>Pathway Analysis]
    D3 --> A16[Functional Annotation<br>and Coordinates]

```
</details>



## Data management plan

postgreSQL for storing processing files and pipelines metadata (copy later as local sqlite DB)

data versioning via file name pattern - do we NEED data versioning at all??

docs and code versioning is via git

metadata versioning is via DB

<details closed>
<summary>Folder structure </summary>
      
``` txt
data/
│
├── raw_data/
│   ├── dna_samples/
│   │   ├── illumina/
│   │   └── nanopore/
│   ├── rna_samples/
│   │   └── fastq/
│   └── references/
│       ├── embryophyte_proteomes/
│       ├── repeat_libraries/
│       ├── busco_lineages/
│
├── pipelines/
│   │
│   ├── 01_dna_assembly/
│   │   ├── input/
│   │   ├── 01_qc_trimming/
│   │   ├── 02_assembly/
│   │   ├── 03_polishing/
│   │   ├── 04_quality_assessment/
│   │   │── results/
│   │   └── logs/
│   │
│   ├── 02_rna_analysis/
│   │   ├── input/
│   │   ├── 01_qc_trimming/
│   │   ├── 02_trinity_assembly/
│   │   ├── 03_star_alignment/
│   │   ├── 04_htseq_quantification/
│   │   ├── 05_deseq2_deg/
│   │   │── results/
│   │   └── logs/
│   │
│   └── 03_annotation/
│       ├── input/
│       ├── 01_repeat_annotation/
│       ├── 02_gene_prediction/
│       ├── 03_functional_annotation/
│       │── results/
│       └── logs/
│  
└── analysis/
      
```
</details>



## The Project Plan (Timeline)

- **Critical path:** Assembly → Annotation → Differential Expression → Pathway Analysis
- **Bottlenecks:** Flye assembly (week 15), BRAKER2 annotation (week 17), and RNA-seq alignment (week 15-16) require significant compute time
- **Buffer:** Week 18 is intentionally left open to handle unexpected delays or debugging


| Week | Task | Tools | Comments | Status/Steps really done (log) |
|:-----|:------|:------|:---------|:----|
| **13** | Draft project plan | Markdown, Mermaid | Initial plan with workflow diagram and data management structure | w13 done  + set up DB for metadata|
| **14** | Set up environment, project structure, and data organization | UPPMAX, git, github, linux | Decide on what tool to use for pipelines organization | WIP, + set up nextflow, make dnaseq pipeline draft, having UPPMAX access issues|
| **14** | Reads preprocessing: trimming + quality check (before and after) | FastQC, Trimmomatic | delayed due to UPPMAX issues to w 15 |
| **15** | Finalize project plan | Markdown | deadline: April 10 |
| **15** | Genome assembly of Nanopore reads | Flye, NextPolish | Flye assembly is memory and processing time expensive |
| **15** | Start pipeline for Assembly of RNA reads | Trinity |  |
| **16** | Polish assembly with Illumina reads | NextPolish, Pilon | **can be time consuming** |
| **16** | Assembly quality assessment | BUSCO, QUAST, BCFtools | BUSCO runs on Viridiplantae odb10; **may take 1-2 hours**; generate statistics table for results |
| **16** | Differential expression pipeline setup | STAR, HTSeq, DESeq2 |  |
| **17** | Structural and functional annotation | BRAKER2, RepeatMasker, eggNOG-mapper | **may take a lot of time** depending on compute resources |
| **17** | Differential expression analysis (including all comparisons) | DESeq2  |  |
| **17** | Annotation results analysis | Custom scripts, Excel, TBD |  |
| **17** | Documentation update and results refinement | Markdown |  |
| **19** | Additional pathway analysis (if time permits) | GSEAPY, GOATOOLS, clusterProfiler | Requires ortholog mapping to Arabidopsis; **enrichment analysis is fast but ortholog mapping may take 1 day** |
| **19** | Documentation update (pathway results) | Markdown | Add pathway figures and enrichment tables to results |
| **21** | Submit materials | GitHub, figshare | Upload final assembly, annotations, count matrix, DEG lists to repository; prepare README |
| **22** | Project presentation | PowerPoint, Markdown | Prepare slides summarizing key results: assembly metrics, DEG statistics, pathway insights |


## Results and Discussion


○ A section for each analysis you run with methods, results, and short
discussion
○ Any general thoughts and discussions about the project
○ Suggestion: Daily log of what you did

<details closed>
<summary> click to expand </summary>


Section A: Genome Assembly
Methods
Input data: Nanopore long reads (79.16 Gb) and Illumina short reads (120.08 Gb)

Tools:

Flye v2.9 for de novo assembly with parameters: --nano-raw and genome size 184 Mb (estimated by GCE)

NextPolish v1.4.0 for long-read polishing (2 rounds)

Pilon v1.24 for short-read polishing (2 rounds)

Quality assessment: BUSCO v5.4.0 (Viridiplantae odb10), QUAST v5.0.2, and BCFtools for variant calling

Results
Assembly statistics:

Total size: 191.61 Mb

Contig N50: 6.60 Mb

BUSCO completeness: 97.0%

GC content: 41.86%

Validation: High consistency with K-mer estimated genome size (184.22 Mb)

Short Discussion
The assembly achieved high contiguity (N50 6.6 Mb) and completeness, comparable to published moss genomes. The BUSCO score of 97% indicates near-complete gene space capture. Polishing with both long and short reads resolved homopolymer errors typical of Nanopore assemblies.

Section B: Genome Annotation
Methods
Repeat masking: RepeatMasker v4.1.2 with Repbase v21.01 and de novo libraries from RepeatModeler

Gene prediction: BRAKER2 v2.1.5 integrating:

RNA-seq evidence (STAR alignments)

Protein homology from 7 embryophyte proteomes

Functional annotation: eggNOG-mapper v2.1.9 for GO terms, KEGG pathways, and protein domains

Results
Repeat content: 34.74% of genome (32.34% transposable elements)

Gene count: 26,898 protein-coding genes

Functional annotation: 82.27% of genes annotated

Gene density: 14.39 genes/100 kb

Short Discussion
The gene count is comparable to other moss genomes, though slightly lower than P. patens (which underwent an additional whole-genome duplication). The high proportion of annotated genes (82%) provides a solid foundation for downstream functional analysis. Repeat content is typical for bryophytes.

Section C: Transcriptome Assembly and Alignment
Methods
De novo assembly: Trinity v2.15.1 on RNA-seq data from 15 samples

Reference-based alignment: STAR v2.7.10a with splice-aware alignment using the assembled genome as reference

Quantification: HTSeq v2.0.2 with -m intersection-nonempty option to generate raw count matrix

Results
Trinity assembly: 88.79% of annotated genes captured in unigenes

STAR alignment rates: 85-92% uniquely mapped reads per sample

Count matrix: 26,898 genes × 15 samples

Short Discussion
The high transcriptome capture rate validates the genome annotation. STAR achieved high alignment rates consistent with a well-assembled reference. The HTSeq count matrix provides the input for downstream differential expression analysis.

Section D: Differential Expression Analysis
Methods
Input: Raw count matrix (26,898 genes × 15 samples) and metadata (condition: control, 1h, 3h, 6h, 12h)

Tool: DESeq2 v1.38.3 in R

Model: ~ condition with Wald test

Threshold: Log2 fold change > 1 or < -1, adjusted p-value < 0.05

Results
Total DEGs: 10,070 (37.44% of all genes)

Upregulated: 3,819

Downregulated: 6,253

Strongest response: 12h treatment

Key upregulated families: HSPs, LEAs, Self-incomp_S1 (12/56 members)

Key downregulated families: PPRs (26/92 members), photosynthesis-related genes

Short Discussion
The strong transcriptional response to heat stress indicates active acclimation mechanisms. Upregulation of heat shock proteins and ROS scavengers aligns with conserved plant heat stress responses. The downregulation of PPR genes suggests impaired organelle RNA editing under stress. The 12h time point showed the largest number of DEGs, indicating progressive stress response.

Section E: Pathway Enrichment Analysis (Optional)
Methods
Ortholog mapping: DIAMOND v2.0.15 against Arabidopsis thaliana proteome (TAIR10) to identify best hits

Pathway databases: KEGG (via KEGGREST) and GO (via GOATOOLS)

Enrichment: Overrepresentation analysis using Fisher's exact test with Benjamini-Hochberg correction

Gene sets: Plant-specific pathways from PlantCyc and KEGG Plant pathways

Results
Enriched GO terms (upregulated):

"protein folding" (GO:0006457)

"response to heat" (GO:0009408)

"response to reactive oxygen species" (GO:0000302)

Enriched KEGG pathways:

Protein processing in endoplasmic reticulum (ko04141)

Plant hormone signal transduction (ko04075)

Enriched GO terms (downregulated):

"photosynthesis" (GO:0015979)

"ATP synthesis coupled proton transport" (GO:0042773)

Short Discussion
Pathway analysis confirms that heat stress activates conserved protein folding and stress response pathways while repressing photosynthesis and energy metabolism. This pattern is consistent with known plant heat stress responses. The results provide a functional context for the observed gene expression changes and highlight potential targets for further investigation in moss stress tolerance.

</details>


<details closed>
<summary> OTHER </summary>

<img width="658" height="165" alt="image" src="https://github.com/user-attachments/assets/83fa321f-c5a8-4233-903e-dee2f6dbc61c" />

<img width="566" height="648" alt="image" src="https://github.com/user-attachments/assets/4eb16983-be95-4691-9ce6-2ba5f95c2ed6" />
<img width="644" height="290" alt="image" src="https://github.com/user-attachments/assets/0119ab9c-c32b-40f7-ae4a-c2e51772fe02" />
<img width="696" height="411" alt="image" src="https://github.com/user-attachments/assets/6066ce18-e81c-4919-9516-9461f386bf33" />
</details>

## Niphotrichum japonicum Genome Analysis Workflow from original article

<details closed>
<summary> click to expand </summary>


```mermaid
flowchart TD
    A1[Illumina NovaSeq<br>Short Reads] --> B2
    A2[Nanopore PromethION<br>Long Reads] --> B6
    A3[Hi-C Sequencing] --> B10
    A4[Illumina NovaSeq<br>RNA-seq Reads] --> C2
    A1 --> O2
    A1 --> O3
    B2 --> A5[GCE<br>K-mer Analysis]
    A6[Repeat Libraries] --> D1
    A7[7 Embryophytes<br>Proteome sequences] --> D2
    A8[10 Moss Genomes<br>CDC & Protein] --> F3
    A8--> F1
    B12 --> A10[Final Assembly<br>14 Pseudochromosomes]
    A10 --> F1

    subgraph B [DNA Sequencing & Genome Assembly]
        B2[Trimmomatic<br>Quality Filtering] --> B4
        B6[NextDenovo<br>De Novo Assembly] --> B7[NextPolish<br>Polishing]
        B7 --> B4[Pilon<br> Correction]
        B4 --> B8[Decontamination validation <br>GC-depth]
        B8 --> B11
        B10[Juicer<br>Valid Data Extraction] --> B11[3D-DNA Pipeline<br>Scaffolding to Chromosomes]
        B11 --> B12[Juicebox<br>Manual Adjustment]
    end

    subgraph C [RNA Sequencing & Transcriptomics]
        C2[Trimmomatic<br>Quality Filtering] --> C3[Trinity<br>De Novo Assembly / Unigenes]
        C3 --> C4[HISAT2<br>Read Mapping to Genome]
        C4 --> C5[StringTie<br>Counts & TPM Calculation]
        C5 --> C6[DESeq2<br>Differential Expression Analysis]
    end

    subgraph Organelle [Organelle Genome Assembly]
        direction LR
        O2[GetOrganelle<br>Chloroplast Assembly] --> O4[Organelle Genome<br>Validation & Annotation]
        O3[NOVOPlasty<br>Mitochondrial Assembly] --> O4
        O4 --> B8
    end

    subgraph D [Genome Annotation]
        D1[Repeat Annotation<br>Piler, LTR_FINDER, RepeatScout,<br>RepeatMasker, Tandem Repeats Finder] --> D2[Gene Prediction<br>BRAKER2]
        D2 --> D3[Functional Annotation<br>DIAMOND, eggNOG-mapper,<br>InterProScan, PANNZER2,<br>KofamKOALA, iTAK]
        D8[TopHat2<br>EST Evidence for Annotation] --> D3
    end

    subgraph F [Genome Analysis]
        F1[Comparative Genomics<br>OrthoFinder] --> F2[Phylogenetic Tree<br>MAFFT + IQ-TREE2 + BEAST2]
        F3[Synteny & WGD Analysis<br>jcvi, WGDI, ksrates,<br>KaKs_Calculator] --> F4[Gene Family Identification<br>BLASTP + InterProScan]
        F4--> F5[Alignment and ML trees<br>MAFFT + IQ-TREE2 + BEAST2]
    end

    subgraph E [Integration & Network Analysis]
        E1[WGCNA<br>Weighted Correlation Network Analysis] 
        E3[Custom Workflow<br>Pecrix et al. 2018]
    end

    A10 --> D1
    A10 --> F3
    A9 --> E1
    A9 --> E3
    A16 --> E3
    C2 --> D8
    E1 --> E2[Co-expression Modules & Hub Genes]
    E3 --> E4[Identification of<br>Physical Gene Clusters 'Islands']
    C6 --> A9[Expression Matrix]
    F --> A15[Orthogroups,<br>Synteny blocks,<br>Gene families]
    D3 --> A16[Functional Annotation<br>and Coordinates]
```
```
</details>
