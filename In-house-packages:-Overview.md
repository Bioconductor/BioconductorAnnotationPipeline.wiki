#### Overview  

The package building process consists of 3 primary steps described in detail on their own page: [Download](https://github.com/Bioconductor/BioconductorAnnotationPipeline/wiki/In-house-packages:-Download), [Parse](https://github.com/Bioconductor/BioconductorAnnotationPipeline/wiki/In-house-packages:-Parse) and [Build](https://github.com/Bioconductor/BioconductorAnnotationPipeline/wiki/In-house-packages:-Build).

The build system is based on a set of (mostly) bash scripts, in
various different directories that are called by the top-level
master.sh script, which is in
>/home/ubuntu/cpg_anno/AnnotationBuildPipeline/annosrc
on the current (as of 10/2015) AMI. This script calls four
sub-scripts:

* src_download.sh  
* src_parse.sh  
* src_build.sh  

That are in the same directory. They do essentially what the names
suggest. The first one goes into each of the sub-directories and runs a specialized bash script (download.sh) in that
directory, that first checks to see if the existing data are current,
and if not, downloads the most recent set of data.

The src_parse.sh does something similar - it goes into each
sub-directory and calls a specialized bash script (getsrc.sh), which
then parses the downloaded data into a useful format.

The src_build.sh script does the same, calling individual getdb.sh
scripts that take the parsed data and insert into various tables in
various SQLite databases.

Each of the individual (download.sh, getsrc.sh, getdb.sh) bash scripts
often call other *ad hoc* scripts within that directory, so there is a
loose hierarchy of scripts calling scripts that changes from directory
to directory.

#### Notes:

The update_individual.sh script appears to be outdated, and Jim MacDonald didn't
run that one. I think it is intended to build all the individual affy
ChipDb packages. Jim outlined how he built the ChipDb packages on the [SOP page](https://hedgehog.fhcrc.org/bioconductor/trunk/bioC/Docs/StandardOperatingProcedure/annotation-build-overview.Rmd).