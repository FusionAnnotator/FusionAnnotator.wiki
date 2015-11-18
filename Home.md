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

Given a file (eg. 'my_fusions.txt') containing a list of fusions (in the first column of some larger report, or just the list of fusions themselves), like so:

```
BCR--ABL1       AML
ACTB--ACTG1     GTEx
ZFP91--RAB6A    Yoshikara_TCGA
ABCB9--ARL6IP4  Blast_pairing
KMT2A--EPS15    Mitelman
PRMT1--AURKB    Nucl_clusters
ZNF580--ZNF510  Prot_clusters
ETV6--ABL2      omim_disease
EML4--ALK       cosmic
```

Run it through FusionAnnotator like so:

    FusionAnnotator \
         --fusion_annot_lib  RESOURCES/Hg19_CTAT_fusion_annotator_lib \
         --annotate my_fusions.txt

It should add annotations as an additional tab-delimited field, generating output like so:

```
BCR--ABL1	AML	Cosmic{samples=5990,mutations=5142,papers=196},GTEx:0.05%,Mitelman{MDS_NOS=2,ALL=5,Nonneo_hemat=2,AUL=2,DLBL=2,AML=14,Heart=7,AL_bi=2,Skin=2,MM=2,CML_ab_t=291,BL=2,RA=2},chimerdb_omim:{AcuteLymphocyticLeukemia},chimerdb_omim:{ChronicMyelogenousLeukemia},chimerdb_pubmed{Chronic myelogenous leukaemia (CML),Chronic myelogeneous leukaemia (CML),acute myelogenous leukemia (AML),chronic myeloid leukemia(CML),chronic myeloid leukemias (CML),Philadelphia positive leukaemia,acute lymphoblastic leukemia(ALL),K562,chronic neutrophilic leukemia and multiple myeloma (IgG kappa),Leukemia,chronic lymphocytic leukemia,acute myeloid leukemia(AML),Chronic myelogenous leukemia (CML),"acute lymphoblastic leukemia (ALL), Chronic myelogeneous leukaemia (CML)",myelodysplastic syndromes (MDS),Philadelphiapositive chronic myelogenous leukemia ,chronic myelomonocytic leukemia,chronic myelogenous leukemia(CML),"CML, ALL",Philadelphianegative chronic myeloid leukaemia,severalleukaemia,B cell precursor leukemia cells,Tcell acute lymphoblastic leukemia (TALL),"chronic granulocytic leukaemiam, chronic myeloid leukaemias, acute myeloid leukaemia",acute lymphoblastic leukemia.,"chronic myeloid leukemia (CML), acute lymphoblastic leukemia(APL)",chronic myeloid leukemia (CML),"chronic myeloid leukemia (CML), acute lymphoblastic leukemia (ALL), acute myeloid leukemia(AML), myeloproliferative disorder (MPD)",Chronic myelogenous leukemia (CML) acute lymphoblastic leukemias (ALL),chronic myeloid leukaemia,childhood acute lymphoblastic leukemia,Chronic myelogenous leukemia (CML) ,"chronic myeloid leukaemia (CML), ALL and AML",chronic myeloid leukaemia(CML),Chronic myeloid leukemia (CML),"chronic myelocytic leukaemia, acute lymphoblastic leukaemia","chronic myeloid leukemia (CML), acute myeloid leukemia (AML)","Tcell acute lymphoblastic leukemia, acute myelomonocytic leukemia",chronic myelogenous leukaemia (CML),"chronic myelogenous leukemia(CML), acute lymphoblastic leukemia(ALL)",Chronic Myeloid Leukaemia (CML),childhood ALL,"PreB acute lymphoblastic leukemia(ALL), positive chronic myelogenous leukemia (CML)",chronic myelogenous leukemia (CML),"chronic myelogenous leukemia (CML), acute myeloid leukemia (AML)",CML,chronic myeloid leukemia ,acute leukemia,adult acute lymphoblastic leukemia(ALL),leukemia,Chronic myeloid leukemia (CML) ,"chronic myelogenous leukemia (CML),myelodysplastic syndromes (MDS),acute myelogenous leukemia(AML)","erythroleukemia, chronic myeloid leukemia (CML)",acute B lymphocytic leukemia,acute undifferentiated leukemia (AUL),acute lymphoblastic leukemia,"chronic myeloid leukemia (CML), Ph+ ALL",Philadelphia chromosome (Ph) positive Chronic myeloid leukaemia (CML),"Philadelphia chromosomenegative (Ph()) nonHodgkin's lymphomas (NHLs), Phpositive (Ph(+)) chronic myelogenous leukemia (CML)",chronic granulocytic leukemia,chronic myelogenous leukemia,Chronic myeloid leukemia(CML),chronic myeloid leukaemia (CML),"chronic myeloid leukemia (CML), acute lymphoblastic leukemia (ALL)","acute lymphoblastic leukemia(ALL), chronic myeloid leukemia (CML), biphenotypic leukemia","chronic myelogenous leukemia (CML), acute lymphoblastic leukemia (ALL)",Philadelphia chromosomepositive leukemias,"chronic myeloid leukemia(CML), acute lymphoblastic leukemia (ALL)",Acute lymphoblastic leukemia (ALL),thrombocythemia,Philadelphia (Ph)positive acute lymphoblastic leukemia (ALL),Chronic myeloid leukaemia (CML),chronic myeloid leukemia,acute lymphoblastic leukemia (ALL),two Ph chromosome positive chronic myelogenous leukemia,Chronic Myeloid Leukemia (CML),Chronic myeloid leukemia,chronic myelocytic leukemia (CML),acute nonlymphocytic leukaemia (ANLL),Chronic myelogenous leukemia,"chronic myelogenous leukemia(CML), mediastinal tumor",Blineage acute lymphoblastic leukemia(Blineage ALL),leukemogenesis,Acute leukaemia,leukemic cells ,"chronic myelogenous leukaemia(CML), Ewing's sarcoma","chronic myeloid leukemia, acute lymphoblastic leukemia",Chronic myelogenous leukemia(CML)}
ACTB--ACTG1	GTEx	BLASTMATCH:{ACTB|ACTG1|pID:92.32|E:0.0},GTEx:36.32%,NUCLCLUST,PROTCLUST
ZFP91--RAB6A	Yoshikara_TCGA	TCGA_num_samples[BRCA:9]
ABCB9--ARL6IP4	Blast_pairing	BLASTMATCH:{ABCB9|ARL6IP4|pID:100.00|E:0.0},NUCLCLUST,NEIGHBORS_OVERLAP:-:+:[1589]
KMT2A--EPS15	Mitelman	Cosmic{samples=131,mutations=9,papers=14},Mitelman{AL_bi=2,ALL=2,AML=7}
PRMT1--AURKB	Nucl_clusters	BLASTMATCH:{AURKB|PRMT1|pID:85.62|E:2e-36},NUCLCLUST
ZNF580--ZNF510	Prot_clusters	PROTCLUST
ETV6--ABL2	omim_disease	chimerdb_omim:{acutemyeloblasticleukemiawithmorphologyM3cellline}
EML4--ALK	cosmic	Cosmic{samples=10751,mutations=680,papers=477},TCGA_num_samples[LUAD:4|THCA:1],chimerdb_pubmed{nonsmallcell lung cancer (NSCLC),nonsmall cell lung cancers (NSCLC),lung cancer,nonsmall cell lung cancer (NSCLC),lung cancers,nonsmall cell lung carcinoma,nonsmallcell lung cancers (NSCLC)}
```

And that's it!



