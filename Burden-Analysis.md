Here we describe how to do burden analysis for one/multiple gene(s) in UKB. and the pipeline works for other cohorts

steps
1. get your data (vcf format) and subset them by your studying samples
2. some QC. this depends on the cohort. In this case, my QC is implemented in the scripts of burden analysis
3a. do annotations for each vcf files 
3b. concatenate your vcf files (this step can be done together with step 3a)
4. identify LOF, CADD, ENCODING and 

UKB WGS data should be downloaded from UKB RAP. This is described in this [page](https://github.com/gan-orlab/tutorials/wiki/13.-UKB-data-(WGS-data)). You can also contact me (Lang)/Sajanth/Rui for data access. They can help you access the data.

In most cases, multiple vcf files will be created for you gene(s). For the burden analysis, you should concatenate them. But the annotation step in the burden analysis takes forever to run. It is better to run annotation on each vcf file and you concatenate the annotation files. 

