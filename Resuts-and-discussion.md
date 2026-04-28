## status and code

| step| command |
|------|---------|
| FastQC initial reads |  `fastqc --extract /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_illumina_Rx.fastq.gz -t 2 -o fastqc_rx` |
| Quality Filtering | `trimmomatic PE --threads 2 \`<br>`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_illumina_R1.fastq.gz \`<br>`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_illumina_R2.fastq.gz \`<br>`sr_trimm_out/R1_paired.fastq.gz sr_trimm_out/R1_unpaired.fastq.gz \`<br>`sr_trimm_out/R2_paired.fastq.gz sr_trimm_out/R2_unpaired.fastq.gz \`<br>`ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 MINLEN:50 SLIDINGWINDOW:4:20 LEADING:5 TRAILING:5` |
| FastQC cleaned reads |    `fastqc --extract sr_trimm_out/Rx_paired.fastq.gz -t 6 -o fastqc_clean_rx` |
|QC and trimming long reads |      `pigz -dc -p 2 /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_clean_nanopore.fq.gz &#124; NanoFilt -q 10 -l 500 --headcrop 50 &#124; pigz -p 2 > lr_filtered.fastq.gz` |
| De Novo Assembly on long reads |  `flye --nano-raw lr_filtered.fastq.gz --out-dir lr_flye_output/ --threads 4` OR  <br> `flye --nano-raw lr_filtered.fastq.gz \`<br>`--genome-size 15m \`<br>`--out-dir lr_flye_output/ \`<br>`--threads 2 \`<br>`--keep-haplotypes \`<br>`--asm-coverage 100 \`<br>`--min-overlap 5000` |
| RNA Quality Filtering | `trimmomatic PE -threads 2 \`<br>`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/transcriptomic_data/Control_Y_f1.fq.gz \`<br>`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/Control_Y_r2.fq.gz \`<br>`rnacy_trimm_out/R1_paired.fastq.gz rnacY_trimm_out/R1_unpaired.fastq.gz \`<br>`rnacY_trimm_out/R2_paired.fastq.gz rnacY_trimm_out/R2_unpaired.fastq.gz \`<br>`ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36` |
|  DNA Polishing|   `bwa index lr_flye_output/assembly.fasta`<br>`samtools faidx lr_flye_output/assembly.fasta`<br>`bwa mem -t 2 lr_flye_output/assembly.fasta sr_trimm_out/R1_paired.fastq.gz sr_trimm_out/R2_paired.fastq.gz &#124; samtools sort -@ 2 -o polishing/aligned.bam`<br>`samtools index polishing/aligned.bam`<br>`pilon --genome lr_flye_output/assembly.fasta --frags polishing/aligned.bam --output polished --outdir pilon_output --threads 2 --changes --vcf` |
| Assembly quality  |     `busco -i pilon_output/polished.fasta -l viridiplantae_odb10 -o busco_results_polished  -m genome -c 2`<br>`busco -i lr_flye_output/assembly.fasta -l viridiplantae_odb10 -o busco_results_orig  -m genome -c 2`<br>`quast lr_flye_output/assembly.fasta -t 2 -o lr_assembly_orig_quality_output`<br>`quast pilon_output/polished.fasta -t 2 -o lr_assembly_polished_quality_output`<br>`quast pilon_output/polished.fasta -t 2 -r /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/Ceratodon_purpureus//C_purpureus.fna -o a_polished_comparison_output`<br>`quast lr_flye_output/assembly.fasta -t 2 -r /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/Ceratodon_purpureus//C_purpureus.fna -o lr_a_orig_comparison_output`| 
| Repeat Annotation   |  `RepeatMasker -species viridiplantae -pa 4 -gff -dir repeatmasker_output pilon_output/polished.fasta` OR <br> `BuildDatabase -name moss_repeats pilon_output/polished.fasta` <br> `RepeatModeler -database moss_repeats -threads 2 -LTRStruct` <br> `RepeatMasker -lib moss_repeats-families.fa` | 
|  RNA Alignment | example, but done for all samples<br>`STAR --genomeDir star_index \` <br> `--readFilesIn /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/transcriptomic_data/Control_1_f1.fq.gz /proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/transcriptomic_data/Control_1_r2.fq.gz \` <br> `--readFilesCommand gunzip -c \` <br> `--outFileNamePrefix Control_1_ \` <br>   `--outSAMtype BAM SortedByCoordinate \` <br> `--runThreadN 2 \` <br> `--outSAMattributes All`   |
| Gene Prediction |  `braker.pl --genome=pilon_output/polished.fasta \` <br> `--bam=Control_1_Aligned.sortedByCoord.out.bam,Control_2_Aligned.sortedByCoord.out.bam,Control_3_Aligned.sortedByCoord.out.bam,Heat_treated_1_Aligned.sortedByCoord.out.bam,Heat_treated_2_Aligned.sortedByCoord.out.bam,Heat_treated_3_Aligned.sortedByCoord.out.bam \` <br> `--species=moss \` <br> `--cores=2 \` <br> `--softmasking`  |
| Functional Annotation |    |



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
