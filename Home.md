# Fusion Annotator

Fusion Annotator gives basic annotations to human fusion genes based on the following resources:

Known fusions:

*  Fusion genes identified in cancer cell lines in The Cancer Genome Atlas based on [previously published work by Yoshikara et al.](http://www.ncbi.nlm.nih.gov/pubmed/25500544)

*  Known fusions from the [Mitelman database](http://cgap.nci.nih.gov/Chromosomes/Mitelman)

*  Fusions in OMIM and identified in Pubmed, as catalogued by [ChimerDB2](http://biome.ewha.ac.kr:8080/FusionGene/)

*  Fusions listed in [Cosmic](http://cancer.sanger.ac.uk/cosmic/fusion) 

and fusion pairs that may not be relevant to cancer, and potential false positives.

*  indication of similar sequences between fusion pairs via BLAST searches.

*  fusions identified in normal tissues from GTEx, provided by [Nicolas Stransky](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4175590/).


## Installing FusionAnnotator

Pull the latest version from the [FusionAnnotator](https://github.com/FusionAnnotator/FusionAnnotator/releases).

Then, run 'make' in the base directory.

## Running FusionAnnotator

Given a list of fusions