Overview of the project
- Goals
> collect insights on heat tolerance mechanism and genes involved of m.japonicum
- Type of sample
[CRA011577](https://ngdc.cncb.ac.cn/gsa/browse/CRA011577)	The RNA clean reads of Niphotrichum japonicum
[CRA011557](https://ngdc.cncb.ac.cn/gsa/browse/CRA011557)	The Hi-C clean reads of Niphotrichum japonicum
[CRA011558](https://ngdc.cncb.ac.cn/gsa/browse/CRA011558)	The Nanopore raw reads of Niphotrichum japonicum
[CRA011555](https://ngdc.cncb.ac.cn/gsa/browse/CRA011555)	The Illumina clean reads of Niphotrichum japonicum
- Type of data

- Which analyses / softwares
dna seq sample illumnia -> 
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
--preprocessed
----
--output
----annotations
----diff_expression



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

19   | additional analysis if i have time and interest + documentation update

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