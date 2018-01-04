## Input files
The ClusterScan archive contains a folder named "tutorial". In this folder you can find a dataset useful to run a cluster search with ClusterScan. There are three files in this folder:

|File|Description|Obt|
|---|---|
|	Tetraodon_nigroviridis_8.88_genes.bed | all genes from Tetraodon are annotated and stored in this bed formatted file. |
|		Tetraodon_nigroviridis_8.88_Pfam.txt | Pfam domain annotations are stored for each protein coding gene in a two-column tab-delimited table. |
|		Pfam-descriptors.txt | all Pfam accession descriptions are stored in this two-column tab-delimited table. It can be used with the --info parameter in order to add a brief description of the cluster ACC in the *summary.csv output. |


The bed file was obtaining parsing the gff3 annotation file (assembly version: 8.0; ensembl version 88) looking for
protein coding genes (type: “gene” at column 3; biotype: “protein_coding” at column 9). Source can be downloaded at
ftp://ftp.ensembl.org/pub/release-88/gff3/tetraodon_nigroviridis/Tetraodon_nigroviridis.TETRAODON8.88.gff3.gz

The file was obtained through BioMart (www.ensembl.org/biomart) selecting:
Database: Ensembl Genes 88
Dataset: Tetraodon genes (TETRAODON 8.0)
Filters: Gene type: protein_coding
Attributes: Gene stable ID
Pfam domain ID

You can run your first ClusterScan analysis and check that the program is working properly by typing:
python
clusterscan.py
clusterdist
./tutorial/Tetraodon_nigroviridis_8.88_genes.bed
./tutorial/Tetraodon_nigroviridis_8.88_Pfam.txt -d 86647 -a Tetraodon_01
in your terminal, from the folder in which you have extracted ClusterScan. Here is also a folder named “results” in
which they are stored output files for exactly the same analysis.