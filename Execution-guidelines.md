## Pipeline execution guidelines
BU-ISCIII currently implements its pipelines using nextflow and singularity; however some of our pipelines are not migrated yet or some specific analysis don't have the enough entity to make a automatic pipeline. 
In these cases we use a standardized organization of the analysis in order to be able to understand an replicate the execution and follow the results (all analysis are performed in ANALYSIS folder following [[bioinformatics]] structure description):
   - samples_id.txt file:
   - lablog:
   - 00-reads:
   - 01-fastQC, 02-preprocessing:

