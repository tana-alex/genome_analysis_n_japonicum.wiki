Overview of the project
- Goals
> collect insights on heat tolerance mechanism and genes involved of m.japonicum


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

- Which analyses / softwares



## Proposed N.japonicum Genome Analysis Workflow

```mermaid

flowchart TD
    A1[Illumina NovaSeq<br>Short Reads] --> B1
    A2[Nanopore PromethION<br>Long Reads] --> B6
    A4[Illumina NovaSeq<br>RNA-seq Reads] --> C2
    B8 --> A5[GCE<br>K-mer Analysis]
    A6[Repeat Libraries] --> D1
    A7[7 Embryophytes<br>Proteome sequences] --> D2
    B8--> A10[Final Assembly<br>Only 3d Chromosome]

    subgraph B [DNA Sequencing & Genome Assembly]
        B1[FastQC<br>Quality Control] --> B2[Trimmomatic<br>Quality Filtering]
        B2--> B3[FastQC<br>Quality Control over cleaned reads]
        B3 --> B4
        B6[Flye<br>De Novo Assembly] --> B7[NextPolish<br>Polishing]
        B7 --> B4[Pilon<br> Correction]
        B4 --> B8[Assembly quality<br>Busco, Quast and BCFtools]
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

- Time frame
- Attention to checkpoints
- Plan for long running times
- Data management plan
postgreSQL for storing processing files and pipelines metadata (copy later as local sqlite DB)
data versioning via file name pattern - do we NEED data versioning at all??
docs and code versioning is via git
metadata versioning is via DB
folder structue 
--input data
----dna
----rna
----?
--indermediate
----
--preprocessed
----
--output
----annotations
----diff_expression



genome_analysis_n_japonicum/
N_japonicum_project/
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
│       │   ├── assembly/
│       │   ├── rna_alignments/
│       │   └── references/
│       ├── 01_repeat_annotation/
│       ├── 02_gene_prediction/
│       ├── 03_functional_annotation/
│       │── results/
│       └── logs/
│  
└── analysis/


<img width="658" height="165" alt="image" src="https://github.com/user-attachments/assets/83fa321f-c5a8-4233-903e-dee2f6dbc61c" />

<img width="566" height="648" alt="image" src="https://github.com/user-attachments/assets/4eb16983-be95-4691-9ce6-2ba5f95c2ed6" />
<img width="644" height="290" alt="image" src="https://github.com/user-attachments/assets/0119ab9c-c32b-40f7-ae4a-c2e51772fe02" />
<img width="696" height="411" alt="image" src="https://github.com/user-attachments/assets/6066ce18-e81c-4919-9516-9461f386bf33" />


Which paper are you working on
○ The project plan

week | task | estimated time | status | comment

13   | set up environment, project and data

13   | project plan draft

14   | Reads preprocessing: trimming + quality check (before and after)

15   | project plan ready

15   | Genome assembly of Nanopore reads.

15   | Differential expression pipeline is set

16   | Polish the assembly with Illumina reads.

16   | Assembly quality assessment with Busco and Quast.

17   |Structural and functional annotation.

17   | Differential expression analysis (including different comparisons)

17   | Anotation results analysis

17   | documentation update and results refinement

19   | additional Pathway analysis if i have time and interest + documentation update

21   | submit materials

22   | project presentation



○ Your goals with the project
○ A section for each analysis you run with methods, results, and short
discussion
○ Any general thoughts and discussions about the project
○ Suggestion: Daily log of what you did



1. Why is the Niphotrichum japonicum moss of interest, on what aspects of it did the authors focus?
1. What different kinds of sequencing data were used for the genome assembly? Why did they use more than one technique?
1. To what extent was the genome sequenced (what resolution)?
1. Why are the authors looking at gene duplications and why are they separating them between whole genome and single-gene duplications?
1. What software was used to annotate the genome and what two strategies were used for gene prediction?
1. What Gene ontology terms camez up when looking at unique genes of N. japonicum?
1. What genes were upregulated and how did they go about finding upregulated genes, what data do they start with etc.?
1. What was the experimental setup to identify genes important for heat stress?
1. What proteins do they identify relating to heat stress and why do they think so?
1. What were the main results and conclusions of this study?


notes from sem March
* only chromosome 3
* checkout available modules for project plan vs paper
* some 3d gemone tooling - Hi-C?
* 


original article

## Niphotrichum japonicum Genome Analysis Workflow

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
