If you have not already done yet, please follow our [ClusterScan Installation](https://github.com/pyrevo/ClusterScan/wiki/ClusterScan-Installation) guide and then come back here.

## Input files
The ClusterScan archive contains a folder named _tutorial_. If you have followed the installation tutorial you can find this the tutorial folder in the **ClusterScan-master** folder. In this folder you can find a dataset useful to run a cluster search with ClusterScan. There are three files in this folder:

|File|Description|Source|
|---|---|---|
|Homo_sapiens.GRCh38.85_genes.bed|[BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) formatted file storing all human protein coding genes.|obtained from the Ensembl [GFF3](ftp://ftp.ensembl.org/pub/release-85/gff3/homo_sapiens/Homo_sapiens.GRCh38.85.gff3.gz) annotation (assembly version: GRCh38; Ensembl version: 85) filtering for protein coding genes (type: “gene”; biotype: “protein_coding”).|
|Homo_sapiens.GRCh38.85_Pfam.txt|two-column tab-delimited file storing the Pfam domain annotations for each protein coding gene.|obtained through the [BioMart](www.ensembl.org/biomart) web server, with filters on "Gene type" ("protein_coding") and "Attributes" ("Gene stable ID" and "Pfam domain ID").|
|Pfam-descriptors.txt|optional two-column tab-delimited file storing all Pfam accession descriptions.|based on the [Pfam](http://pfam.xfam.org/) domain database.

You can also take a look at these files in order to see how to format your own input files.

## Testing ClusterScan
You can run your first ClusterScan analysis and check that the program is working properly by typing in your terminal, from the tutorial folder, the code below:
```
python clusterscan.py clusterdist Homo_sapiens.GRCh38.85_genes.bed Homo_sapiens.GRCh38.85_Pfam.txt --info Pfam-descriptors.txt -a human_01
```

## Output files
If everything goes well, you should have the following files in the tutorial folder: 

|File|Description|
|---|---|
|	human_01_clusters.tsv | stores the coordinates of all the clusters found. It contains an unique ID for each cluster; the category to which the cluster belongs; the chromosome/scaffold (chr) on which it resides; its start and end coordinates; the number of features within the cluster (n_features) and the number of features which overlap the cluster but belong to a different kind of category (n_bystanders). |
|		human_01_clusters.bed | a bed version of the previous file for bedtools/bedops compatibility. Fields respect the format and  are (from first to last column): chromosome/scaffold on which the cluster resides; its start/end coordinates using a 0-based start and 1-based end system of coordinates; the cluster ID; the number of features within the cluster; the strand; the category describing the cluster. |
|		human_01_summary.tsv | contains a category based summary of the cluster analysis with the category; the number of clusters found for each category (n_clusters); the total number of features found for clusters belonging to each category (n_ft); the number of bystanders (n_bs); the number of features and bystanders found in the clusters which contains the minimal and the maximal number of these features (max_ft and min_ft / max_bs and min_bs) for each category. |
|		human_01_features.tsv | a list of features found to be in overlap with clusters. It contains the chromosome/scaffold (chr) on which the feature resides; its start and end coordinates; the feature name; the score; the strand; the ID of the cluster to which it overlaps; the category to which the cluster (and the feature) belongs. |
|		human_01_bystanders.tsv | a list of bystanders found to be in overlap with clusters. It contains the chromosome/scaffold (chr) on which the feature resides; its start and end coordinates; the feature name; the score; the strand; the ID of the cluster to which it overlaps; the category to which the cluster (but no the feature) belongs. |
|		human_01_distribution.pdf | an histogram which shows the distribution of features in the top-10 categories by number of features. |

There is also a folder named “results” in which output files for exactly the same analysis are stored. You can check your output comparing them with these files.