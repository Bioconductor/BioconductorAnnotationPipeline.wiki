#### Resources  
##### Current:
* go  
  ftp://ftp.geneontology.org/pub/go/godatabase/archive/latest-lite/
* unigene  
  ftp://ftp.ncbi.nih.gov/repository/UniGene/
* gene   
  ftp://ftp.ncbi.nlm.nih.gov/gene/DATA  
Used to create organism specific sqlite dbs. We only keep gene2accession and gene2unigene mapping
data extracted from both Entrez Gene and UniGene used to generate the probe to Entrez Gene mapping for individual chips.
* goext  
  http://www.geneontology.org/external2go  
  EC number and GO ID mapping
* ucsc  
  ftp://hgdownload.cse.ucsc.edu/goldenPath/  
* yeast  
  http://downloads.yeastgenome.org/
* ensembl  
  ftp://ftp.ensembl.org/pub/current_fasta
* plasmoDB   
   http://plasmodb.org/common/downloads/release-25/Pfalciparum3D7/txt/
* pfam   
  ftp://ftp.ebi.ac.uk/pub/databases/Pfam/current_release  
* tair
  ftp://ftp.arabidopsis.org
  Last release was April 2015. Used to build db0 and OrgDb packages. Data are static but for Bioconductor 3.3 they were rebuilt and reversioned. If another release doesn't come out before Fall 2016 ask on biocdevel if we want to keep this.

##### Propagated but not rebuilt:
* inparanoid  
  Last release was 2007; intermingled with flybase ...  
* KEGG.db


#### Scripts  
src_download.sh calls data-specific download.sh

#### Packages:  
* db0  
Contain the chipmapsrc* and chipsrc* sqlite dbs in inst/extdata.
* OrgDb  
* ChipDb  
* TxDb  
Code is completely self-contained in GenomicFeatures::scripts/makeTxDbs.R which downloads and processes the data.
Nothing on the AMI is relevant to the TxDb packages other than an upload directory where the packages were staged before the final push.
