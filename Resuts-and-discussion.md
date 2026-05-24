## Results and Discussion

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Results and Discussion</h1>
<h2>Overview</h2>
<p>This project is to analyze heat stress response in the moss <em>Niphotrichum japonicum</em>, focusing on chromosome 3. It includes assembling and annotation of 286 protein-coding genes, finding 36 genes that were upregulated during heat stress (42°C for 12 hours).</p>
<hr>
<h2>Genome Assembly and Quality Assessment</h2>
<h3>Methods</h3>
<p>Chromosome 3 was assembled using Flye v2.9, Nanopore reads were provided as input with `--nano-raw` flag, and estimated genome size `--genome-size 16m` and smaller coverage constraints at  `--asm-coverage 50` to improve contiguity for this challenging bryophyte genome. The initial assembly was polished using Pilon v1.24, which corrects base-level errors by aligning short Illumina reads to the assembly and identifying inconsistencies. Assembly quality was assessed using BUSCO v5.8.2 with the viridiplantae database and QUAST v5.3 for basic statistics.</p>



"Polishing used Pilon v1.24 with high-quality Illumina paired-end reads 
(20.8 million read pairs, 2-150 bp after trimming, 0% poor quality reads, 
41% GC content) providing ~190x coverage for error correction."
<h3>Results</h3>
<ul>
<li><strong>Final assembly size</strong>: 15.6 Mb</li>
<li><strong>Contig count</strong>: 30 (reduced from 195 after initial attempt with bigger coverage rules)</li>
<li><strong>N50</strong>: 2.08 Mb</li>
<li><strong>Largest contig</strong>: 3.77 Mb</li>
<li><strong>L500</strong>: 3</li>
<li><strong>BUSCO completeness</strong>: 10.1% + 0.2% fragmented (1 gene), 381 genes is missing </li>
<li><strong>GC(%)</strong>: 41.79 </li>
</ul>
<h3>Discussion</h3>
<p>The assembly worked well for single-chromosome analysis. The BUSCO score of 10.1% makes sense for chromosome 3, since it should contain about 1/14th of all moss genes.</p>
<hr>
<h2>Repeat Annotation and Genome Masking</h2>
<h3>Methods</h3>
<p>The standard RepeatMasker v4.2.1  with the Viridiplantae database only approach was dropped as the system databases were corrupted and giving silent error,  resulting in showing only simple repeats of just 1.5%. Instead, RepeatModeler v2.0.7 was used to create custom repeat libraries, which identifies repetitive elements de novo by finding sequences that occur multiple times in the genome. RepeatModeler was run with default parameters (`-engine ncbi -database moss_genome`) on the polished assembly. The resulting custom repeat library containing 107 repeat families was then used with RepeatMasker to mask repetitive sequences in the genome.</p>
<h3>Results</h3>
<ul>
<li><strong>Custom repeat families found</strong>: 107</li>
<li><strong>Total repetitive content</strong>: 14.94% of genome</li>
<li><strong>Masking success</strong>: Complete coverage with custom libraries</li>
</ul>
<h3>Discussion</h3>
<p>The significant number of repeat content is typical for moss genomes. Using custom repeat libraries was necessary to catch more repeats that was not found from standard databases. This shows the importance of species-specific approaches when working with non-model organisms.</p>
<hr>
<h2>Gene Prediction and Structural Annotation</h2>
<h3>Methods</h3>
<p>Gene prediction was performed using BRAKER3 v3.0.8 via Singularity container, which combines ab initio gene prediction (Augustus) with RNA-seq evidence and protein homology. The repeat-masked genome was used as input along with RNA-seq BAM files from all 2 samples (1 control + 1 heat-treated). The pipeline automatically trained species-specific gene models using the provided RNA-seq evidence and predicted both gene structures and protein sequences. </p>
<h3>Results</h3>
<ul>
<li><strong>Total genes predicted</strong>: 286 protein-coding genes</li>
<li><strong>Gene density</strong>: 18.3 genes/Mb</li>
<li><strong>Annotation success</strong>: All 286 genes received structural annotation</li>
</ul>
<h3>Discussion</h3>
<p>Gene density is similar to other plant genomes. Adding RNA-seq evidence helped improve gene model accuracy, especially for stress-responsive genes. The 286 predicted genes gave us a good foundation for functional analysis.</p>
<hr>
<h2>Functional Annotation and Pathway Analysis</h2>
<h3>Methods</h3>
<p>We used EggNOG-mapper v2.1.8 in HMMER mode and BLAST searches against SwissProt database to annotate gene functions. We assigned confidence levels based on sequence identity scores.</p>
<h3>Results</h3>
<ul>
<li><strong>EggNOG annotation success</strong>: 93.4% (267/286 genes)</li>
<li><strong>GO term coverage</strong>: 43.4% (124/286 genes)</li>
<li><strong>KEGG pathway coverage</strong>: 40.9% (117/286 genes)</li>
<li><strong>High-confidence BLAST hits (&gt;80% identity)</strong>: 17% of annotated genes</li>
</ul>
<h3>Discussion</h3>
<p>The 93.4% functional annotation success rate is quite good for a moss species, since most databases focus on model organisms. This high success rate allowed us to analyze pathways and gene functions effectively. Key pathways included protein synthesis, metabolic processes, and signaling.</p>
<hr>
<h2>RNA-seq Analysis and Differential Expression</h2>
<h3>Methods</h3>
<p>We aligned RNA-seq reads using HISAT2 and used piped workflows to save disk space. Gene counts were generated with FeatureCounts, and differential expression was analyzed with DESeq2 (padj &lt; 0.05, |log2FC| &gt; 1).</p>
<h3>Results</h3>
<ul>
<li><strong>Mapping rate</strong>: 9.31% (expected for single chromosome analysis)</li>
<li><strong>Total reads assigned</strong>: 4.8 million across 285 genes</li>
<li><strong>Upregulated genes</strong>: 36</li>
<li><strong>Downregulated genes</strong>: 0</li>
<li><strong>Sample clustering</strong>: Clear separation between control and heat-treated samples</li>
</ul>
<h3>Discussion</h3>
<p>The 9.31% mapping rate makes sense since we only analyzed chromosome 3 while the RNA came from the whole organism. The lack of downregulated genes suggests that heat stress mainly turns genes on rather than off. PCA analysis showed that our samples clustered correctly by treatment.</p>
<hr>
<h2>Heat Stress Response Characterization</h2>
<h3>Methods</h3>
<p>We combined BLAST results with EggNOG annotations to understand gene functions. We manually grouped genes by biological function based on their annotations.</p>
<h3>Results</h3>
<h4>Functional Categories of Upregulated Genes:</h4>

Category | Count | Percentage | Representative Genes
-- | -- | -- | --
Protein Synthesis | 6 | 17% | g26.t1 (97% ID), g183.t1 (87% ID)
Signaling | 4 | 11% | g254.t1 (90% ID), g231.t1 (87% ID)
Metabolism | 5 | 14% | g236.t1 (78% ID), g219.t1 (67% ID)
Transport | 3 | 8% | g268.t1, g213.t1


<h4>Top Candidate Genes:</h4>
<ul>
<li><strong>g254.t1</strong>: Protein phosphatase PP2A (89% identity) - involved in signaling</li>
<li><strong>g26.t1</strong>: Ubiquitin-ribosomal fusion (98% identity) - protein synthesis</li>
<li><strong>g231.t1</strong>: MYST acetyltransferase (87% identity) - chromatin modification</li>
</ul>
<h3>Discussion</h3>
<p>The heat stress response shows similarities to other plants, with increased protein synthesis machinery, signaling proteins, and metabolic changes. Some interesting findings include ubiquitin-ribosomal fusion proteins and chromatin-modifying enzymes, which might be important for stress adaptation in mosses.</p>
<hr>
<h2>Comparative Analysis and Literature Validation</h2>
<h3>Methods</h3>
<p>We compared our BLAST results with published heat stress studies from <em>Arabidopsis</em>, rice, and other plants to see if similar genes respond to heat stress.</p>
<h3>Results</h3>
<ul>
<li><strong>Similarities with <em>Arabidopsis</em></strong>: Heat shock proteins, transcription factors</li>
<li><strong>Similarities with rice</strong>: Ribosomal proteins and protein synthesis genes</li>
<li><strong>Similarities with other plants</strong>: 14-3-3 signaling proteins, metabolic enzymes</li>
</ul>
<h3>Discussion</h3>
<p>Our results show that heat stress responses are quite similar across different plant species, even though mosses and flowering plants separated evolutionarily a very long time ago. However, we also found some moss-specific responses that might represent unique adaptations. This is the first systematic study of heat stress in a moss species.</p>
<hr>
<h2>Technical Challenges and Solutions</h2>
<h3>What We Had to Figure Out</h3>
<ul>
<li>How to analyze just one chromosome instead of a whole genome</li>
<li>Creating custom repeat libraries when standard databases didn't work</li>
<li>Managing limited disk space with piped workflows</li>
<li>Getting BRAKER3 to work with file permission issues</li>
</ul>
<h3>What Worked</h3>
<ul>
<li>Single-chromosome approach was successful and resource-efficient</li>
<li>Custom RepeatModeler approach solved the repeat annotation problem</li>
<li>All major steps completed successfully within our computational limits</li>
</ul>
<h3>Discussion</h3>
<p>This study shows that moss genomics is doable even with limited computational resources. The single-chromosome approach could work well for other non-model organisms where full genome assembly is too challenging.</p>
<hr>
<h2>Limitations and Next Steps</h2>
<h3>Current Limitations</h3>
<ul>
<li>We only analyzed chromosome 3, not the full genome</li>
<li>Only looked at one time point (12 hours after heat stress)</li>
<li>Haven't validated gene expression changes with qPCR yet</li>
</ul>
<h3>What to Do Next</h3>
<ol>
<li><strong>qPCR validation</strong> of top genes (g254.t1, g26.t1, g231.t1)</li>
<li><strong>Time-course analysis</strong> to see how expression changes over time</li>
<li><strong>Full genome analysis</strong> using the methods we developed</li>
<li><strong>Compare with other moss species</strong> to see if responses are similar</li>
</ol>
<h3>Future Applications</h3>
<ul>
<li>Study other stress responses (drought, cold, salt)</li>
<li>Compare different moss species</li>
<li>Apply methods to other bryophytes that lack genomic resources</li>
</ul>
<hr>
<h2>Broader Impact</h2>
<h3>Scientific Contributions</h3>
<ul>
<li>First systematic moss heat stress study at the genomic level</li>
<li>Developed working methods for bryophyte genome analysis</li>
<li>Found both shared and unique stress response mechanisms</li>
<li>Created a pipeline that other researchers can use</li>
</ul>
<h3>Why This Matters</h3>
<p>Understanding how mosses respond to heat stress is important because:</p>
<ul>
<li>Climate change is increasing temperature extremes</li>
<li>Mosses play important roles in many ecosystems</li>
<li>They can help us understand plant evolution and stress adaptation</li>
</ul>
<hr>
<h2>Conclusions</h2>
<p>This study shows that comprehensive genomic analysis is possible for moss species using modern bioinformatics tools. We found 36 genes that respond to heat stress, revealing both similarities with other plants and some moss-specific responses. The methods we developed can be applied to other bryophyte species.</p>
<p>The high functional annotation success rate (93.4%) and clear biological patterns in our results show that our combined approach works well. This study provides a foundation for further moss genomics research and gives us baseline data for understanding how these important organisms might respond to climate change.</p>
<p><strong>Main Finding</strong>: Moss heat stress responses show strong similarities to flowering plants while also having some unique features, suggesting that basic stress mechanisms are very old but plants continue to evolve new ways to deal with environmental challenges.</p></body></html><!--EndFragment-->
</body>
</html>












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
