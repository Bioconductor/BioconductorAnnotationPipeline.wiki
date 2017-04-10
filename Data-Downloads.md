This page describes the data downloaded to make the annotations and attempt to identify which are current or stale. The sections below are named the same as the code directory that holds the scripts.

#### Scripts  
The src_download.sh script is the 'master' script which calls all data-specific (e.g., go, gene, ensembl, ...) download.sh scripts. It's best to run one data type at a time and comment out the rest. If a data type completes, confirm new data have been downloaded in the data-specific directory. If no new data were downloaded, check the timestamp on web site against the *SOURCEDATE variable in data-specific env.sh.

#### Data directories:
* blast2go  
  Scripts in the blast2go/ directory are only run in the build stage - not download or parse. At some point the change was made to get the data from the UniProt site instead of the blast2go site. Data are now downloaded from UniProt and processed on-the-fly in the byPassBlast2GoAndInsteadUseUniProt.R script.
* go  
  Appears to be current, now updated weekly at  
  ftp://ftp.geneontology.org/pub/go/godatabase/archive/latest-lite/
* unigene  
  Last downloads are from 2013. Web site documentation indicates data are updated more frequently via the web interface; not sure why the ftp archives are so old.  
  ftp://ftp.ncbi.nih.gov/repository/UniGene/
* uniprot
  Scripts in this directory are only run in the build stage (not download or parse). No data are downloaded but uniprot.ws is used to get UniProt, pfam and prosite ids. pfam and prosite tables are added to chipsrc_*.sqlite; IPI data are taken from old chipsrc_*.sqlite files. 
* gene   
  Updated daily.  
  ftp://ftp.ncbi.nlm.nih.gov/gene/DATA  
Used to create organism specific sqlite dbs. We only keep gene2accession and gene2unigene mapping
data extracted from both Entrez Gene and UniGene used to generate the probe to Entrez Gene mapping for individual chips.
* goext  
  Maps GO to external classification systems (other vocabularies).  
  http://www.geneontology.org/external2go  
* ucsc  
  Gets data for 13 organisms; source code ranges from 2010-present because genome update occur at different times.  NOTE: manually update env.sh with most current build (HGPSOURCEURL_* variable).
  ftp://hgdownload.cse.ucsc.edu/goldenPath/  
* yeast  
  http://downloads.yeastgenome.org/
* ensembl  
  We get the fasta cdna and pep files.  
  ftp://ftp.ensembl.org/pub/current_fasta
* plasmoDB   
  No automatic date detection on this one; file date and name must be set by hand in env.sh.  
  http://plasmodb.org/common/downloads/release-25/Pfalciparum3D7/txt/
* pfam   
  Protein families represented by multiple sequence alignments.  
  ftp://ftp.ebi.ac.uk/pub/databases/Pfam/current_release  
* inparanoid  
  We are frozen at version 6.1 (2007); it looks like the last version was 8.0 (2013).  
  http://inparanoid.sbc.su.se/download/old_versions/History
  Not sure it's worth updating at this point; probably better to find a more current replacement. The scripts in this directory update flybase which is still active.  
  ftp://ftp.flybase.net/releases/current/precomputed_files/genes/

#### Inactive data:
* KEGG.db  
* inparanoid  
* tair  
  ftp://ftp.arabidopsis.org
  Last download was April 2015 (TAIR10). Download script is not run but the parse and build are to run so the most current GO gets inserted. Last release was April 2015. Used to build db0 and OrgDb packages. Data are static but for Bioconductor 3.3 packages were rebuilt and reversioned. If another release doesn't come out before Fall 2016 ask on biocdevel if we want to keep this.


