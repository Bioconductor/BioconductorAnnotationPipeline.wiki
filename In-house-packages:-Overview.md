#### Overview: 

Code in this package is for building OrdDb, ChipDb, chip and TxDb packages. As of Bioconductor 3.3 we propagate but no longer build microarray packages. The leaves the OrgDb and TxDb

Building of BSGenome, SNPlocs and XtraSNPlocs is done by Herve.

#### Script overview: 

The build system is based on a set of (mostly) bash scripts, in various different directories that are called by the top-level master.sh script which calls sub-scripts.  
High-level steps:  
* data download and prep  
  Run the [download](https://github.com/Bioconductor/BioconductorAnnotationPipeline/wiki/In-house-packages:-Download,   [parse](https://github.com/Bioconductor/BioconductorAnnotationPipeline/wiki/In-house-packages:-Parse) and [build]  (https://github.com/Bioconductor/BioconductorAnnotationPipeline/wiki/In-house-packages:-Build) scripts.
  These output the chipsrc* and chipmapsrc*, GO, PFAM, ensembl and other intermediate sqlite dbs
* compute map_counts  
  Run map_counts/getdb.sh which counts tables in a subset of the chipsrc databases and puts the counts in
  individual chipsrc tables in map_counts.sqlite. The R code in that dir then goes through the tables to make
  sure the counts for the current run are comparable to the previous run.
* make the db0 pacakges
  Use newPipe/makeDbZeros.R; pass in the version
* install the db0 packages  
* generate GO.db, KEGG.db, PFAM.db and inparanoid packages
* modify the version for the OrgDb packages in AnnotationForge/inst/  
* generate the OrgDb packages

### FIXME:
* ANNDBPKG_INDEX.TXT in AnnotationForge/inst/exdtat/GentlemanLab has hard-coded versions for (all?) packages.
* Should IPI identifiers be removed from the pfam and prosite tables of chipsrc sqlite dbs for human,
  mouse, rat, zebrafish, bovine, and chicken? IPI was a database of protein IDs maintained by 
  Embl-Ebi that was closed in 2011; replacements are RefSeq and EnsemblProt IDs.
* new solution for tRNAs:  
  Marc's notes in makeTerminalDBPkgs:
  this last script is out of repair (but we need a new solution for tRNAs anyways)
  source(system.file("script","maketRNAFDb.R", package="GenomicFeatures"))
  TODO: I need to edit the following script so that it makes it in the TxDbOutDir...
  I think this has been superceded by something better (AnnotationHub)
  source(system.file("script","maketRNAFDb.R", package="GenomicFeatures"))  
* old scripts
  The update_individual.sh script appears to be outdated, and Jim MacDonald didn't
  run that one; it was intended to build all the individual affy
  ChipDb packages. Jim outlined how he built the ChipDb packages on the [SOP page]  (https://hedgehog.fhcrc.org/bioconductor/trunk/bioC/Docs/StandardOperatingProcedure/annotation-build-overview.Rmd).