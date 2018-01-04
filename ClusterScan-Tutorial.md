## Input files
The ClusterScan archive contains a folder named "tutorial". In this folder you can find a dataset useful to run a cluster search with ClusterScan. There are three files in this folder:

|File|Description|Source|
|---|---|---|
|Homo_sapiens.GRCh38.85_genes.bed|BED formatted file storing all human protein coding genes.|obtained from the Ensembl [GFF3](ftp://ftp.ensembl.org/pub/release-85/gff3/homo_sapiens/Homo_sapiens.GRCh38.85.gff3.gz) annotation (assembly version: GRCh38; Ensembl version: 85) filtering for protein coding genes (type: “gene”; biotype: “protein_coding”).|
|Homo_sapiens.GRCh38.85_Pfam.txt|two-column tab-delimited file storing the Pfam domain annotations for each protein coding gene.|obtained through the [BioMart](www.ensembl.org/biomart) web server, with filters on "Gene type" ("protein_coding") and "Attributes" ("Gene stable ID" and "Pfam domain ID").|
|Pfam-descriptors.txt|optional two-column tab-delimited file storing all Pfam accession descriptions.|based on the [Pfam](http://pfam.xfam.org/) domain database.

You can also take a look at these files in order to see how to format your own input files.

## Testing ClusterScan
You can run your first ClusterScan analysis and check that the program is working properly by typing in your terminal, from the tutorial folder, the code below:
```
python clusterscan.py clusterdist Homo_sapiens.GRCh38.85_genes.bed Homo_sapiens.GRCh38.85_Pfam.txt --desc Pfam-descriptors.txt -a human_01
```

## Output files
There is also a folder named “results” in which output files for exactly the same analysis are stored. You can check your output comparing them with these files.