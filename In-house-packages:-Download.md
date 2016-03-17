# Downloading (src_download.sh)

## resources  
* go  
* gene   
Used to create organism specific sqlite dbs. We only keep gene2accession and gene2unigene mapping
data extracted from both Entrez Gene and UniGene used to generate the probe to Entrez Gene mapping for individual chips.
* goext  
EC number and GO ID mapping
* ucsc  
* yeast  
* tair  
* ensembl  
* plasmoDB    
  NOTE: The date in download.sh must be checked manually before each release; currently no way to auto-detect date
* pfam   
  FIXME: can't find data; last date not hard-coded, is it 2013-March12 saved data? 
* inparanoid  
  FIXME: last date is 2007; keep it? Do flybase IDs need to be updated each time?

## scripts  
src_download.sh calls data-specific download.sh

## TODO:
- If data haven't changed we should just bump version and not re-generate; ie, don't run the 'parse' and 'build' scripts?