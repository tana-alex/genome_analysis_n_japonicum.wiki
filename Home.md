## Project Goals 

Original article goal: collect insights on heat tolerance mechanism and genes involved of m.japonicum

Produce a high-quality draft genome assembly of Niphotrichum japonicum using Nanopore long reads and Flye, followed by polishing with NextPolish and Pilon, and validate completeness with BUSCO and QUAST.

Align RNA to support gene annotation and validate expressed genes.

Predict and functionally annotate protein-coding genes using BRAKER2 with RNA-seq evidence and proteome homology, supported by repeat masking with RepeatMasker.

Perform differential expression analysis on RNA-seq data from heat stress time course using STAR alignment, HTSeq counting, and DESeq2.

Conduct optional pathway enrichment analysis on differentially expressed genes using GO and KEGG databases (via ortholog mapping) to identify heat stress response mechanisms.


- Type of sample
[CRA011577](https://ngdc.cncb.ac.cn/gsa/browse/CRA011577)	The RNA clean reads of Niphotrichum japonicum
[CRA011557](https://ngdc.cncb.ac.cn/gsa/browse/CRA011557)	The Hi-C clean reads of Niphotrichum japonicum
[CRA011558](https://ngdc.cncb.ac.cn/gsa/browse/CRA011558)	The Nanopore raw reads of Niphotrichum japonicum
[CRA011555](https://ngdc.cncb.ac.cn/gsa/browse/CRA011555)	The Illumina clean reads of Niphotrichum japonicum
- Type of data

## Needed Data 

### Cleaned Chromosome 3 file:
* /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data.
* whole genome: /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/whole_genome_data


### original from the Article

| Sample Type | Data Type | Description | Source in Article |
|:------------|:----------|:------------|:------------------|
| **Gametophyte tissue** | DNA (Illumina short-read) | 120.08 Gb, 150 bp paired-end for genome survey and polishing | "Materials and methods: DNA sequencing" |
| **Gametophyte tissue** | DNA (Nanopore long-read) | 79.16 Gb for de novo assembly | "Materials and methods: DNA sequencing" |
| **Gametophyte tissue** | RNA (Illumina RNA-seq) | 15 samples: control (20°C) + 4 heat stress time points (1h, 3h, 6h, 12h at 42°C), 3 biological replicates each | "Materials and methods: Heat stress experiments" |
| **Reference Data** | 7 embryophyte proteomes | *A. thaliana*, *A. filiculoides*, *M. polymorpha*, *O. sativa*, *P. patens*, *S. cucullata*, *S. moellendorffii* for BRAKER2 training | "Materials and methods: Gene annotation" |
| **Reference Data** | Repeat libraries | Repbase v21.01 + de novo repeat libraries for RepeatMasker | "Materials and methods: Repeat annotation" |


## Proposed Workflow

<details closed>
<summary>Tools Used in the Bioinformatics Flow</summary>


### DNA Sequencing & Genome Assembly
| Tool | Purpose |
|------|---------|
| **FastQC** | Quality control of raw and cleaned short reads |
| **Trimmomatic** | Quality filtering & adapter trimming for short reads |
| **Filtlong / NanoFilt** | Quality control and trimming for Nanopore long reads |
| **Flye** | *De novo* assembly of long reads |
| **NextPolish** | Polishing the assembled genome |
| **Busco, Quast, BCFtools** | Assembly quality assessment |

### RNA Sequencing & Transcriptomics
| Tool | Purpose |
|------|---------|
| **Trimmomatic** | Quality filtering of RNA-seq reads |
| **STAR** | RNA-seq read alignment to reference genome |
| **HTSeq** | Generate feature count matrix from aligned RNA-seq data |
| **DESeq2** | Differential expression analysis |

### Genome Annotation
| Tool | Purpose |
|------|---------|
| **RepeatMasker** | Repeat annotation in the genome |
| **BRAKER2** | Gene prediction (integrates RNA-seq & protein evidence) |
| **eggNOG-mapper** | Functional annotation of predicted genes |

### Additional / Supportive Tools
| Tool | Purpose |
|------|---------|
| **GCE** | *K*-mer analysis for genome characteristics |
| **KEGG & GO** | Optional pathway analysis from expression data |

</details>

<details open>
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
  A10 --> C4


    style B1 fill:#d9ead3
         style B2 fill:#d9ead3
        style B3 fill:#d9ead3

        style B5 fill:#d9ead3

        style B6 fill:#f4cccc
        style B7 fill:#d9ead3
        style B8 fill:#d9ead3
        style D1 fill:#fff2cc

        style C2 fill:white

    subgraph B [DNA Sequencing & Genome Assembly]
        B1[FastQC<br>Quality Control] --> B2[Trimmomatic<br>Quality Filtering]
        B2--> B3[FastQC<br>Quality Control over cleaned reads]
        B3 --> B7
        B5[QC and trimming<br> NanoFilt]  --> B6
        B6[Flye<br>De Novo Assembly] --> B7[NextPolish<br>Polishing]
        B7 --> B8[Assembly quality<br>Busco, Quast and BCFtools]
    end

    subgraph C [RNA Sequencing & Transcriptomics]
        C2[Trimmomatic<br>Quality Filtering] --> C4[STAR<br>RNA Alignment]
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

docs and code versioning is via git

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
| **14->16** | Reads preprocessing: trimming + quality check (before and after) | FastQC, Trimmomatic | delayed due to UPPMAX issues -> done in w16 |
| **15** | Finalize project plan | Markdown | deadline: April 10 -> done |
| **15->16** | Genome assembly of Nanopore reads | Flye, NextPolish | Flye assembly is memory and processing time expensive -> WIP w16 |
| **15->16** | Start pipeline for RNA reads | Trimmomatic, STAR|  |
| **16** | Polish assembly with Illumina reads | NextPolish, Pilon | **can be time consuming** |
| **16** | Assembly quality assessment | BUSCO, QUAST, BCFtools | BUSCO runs on Viridiplantae odb10; **may take 1-2 hours**; generate statistics table for results |
| **16** | Differential expression pipeline setup | STAR, HTSeq, DESeq2 |  |
| **17** | Structural and functional annotation | BRAKER2, RepeatMasker, eggNOG-mapper | **may take a lot of time** depending on compute resources |
| **17** | Differential expression analysis (including all comparisons) | DESeq2  |  |
| **17** | Annotation results analysis | Custom scripts, Excel, TBD |  |
| **18** | Documentation update and results refinement | Markdown | **annotation lab** |
| **19** | Additional pathway analysis (if time permits) | GSEAPY, GOATOOLS, clusterProfiler | Requires ortholog mapping to Arabidopsis; **enrichment analysis is fast but ortholog mapping may take 1 day** |
| **19** | Documentation update (pathway results) | Markdown | Add pathway figures and enrichment tables to results |
| **21** | Submit materials | GitHub, figshare | Upload final assembly, annotations, count matrix, DEG lists to repository; prepare README |
| **22** | Project presentation | PowerPoint, Markdown | Prepare slides summarizing key results: assembly metrics, DEG statistics, pathway insights |



</details>

## Appendix: Niphotrichum japonicum Genome Analysis Workflow from original article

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

</details>
