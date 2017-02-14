# Imputing KIR type from SNP data

[Vukcevic et al.](http://www.cell.com/ajhg/fulltext/S0002-9297(15)00369-9) developed the 
[KIR\*IMP](http://imp.mcri.edu.au/hla/) method to impute KIR types from SNP data.
KIR\*IMP uses the random forest model to compute a probability distribution of KIR types, given SNP type.
The SNP types needs to be phased (for instance using [SHAPEIT](https://mathgen.stats.ox.ac.uk/genetics_software/shapeit/shapeit.html) and [duoHMM](https://mathgen.stats.ox.ac.uk/genetics_software/duohmm/duohmm.html)).
The model is trained on a phased dataset from the UK, that was SNP typed with Illumina "Immunochip".
**TODO: what array is this exactly? [Infinium ImmunoArray-24 v2.0 BeadChip (pdf)](https://www.illumina.com/content/dam/illumina-marketing/documents/products/product_information_sheets/infinium-human-immunoarray-24-product-info-sheet-370-2015-002.pdf) is not exactly what is [referred to](https://www.ncbi.nlm.nih.gov/pubmed/21345260) in the paper**
The UK dataset is also typed for copy number at 17 KIR loci. Therefore the method can not be used to type allelic variation (e.g. KIR2DL1\*001 vs KIR2DL1\*002). 

## Performance of KIR\*IMP for different Illumina SNP arrays

301 SNPs are included in the model, but a model that only uses 12 most informative SNPs reaches similar accuracy.
Unfortunately, the [Global Screening Array](https://support.illumina.com/array/array_kits/infinium-global-screening-array.html) only has 26 SNPs at the KIR locus, and these do not contain (all) the most informative SNPs. This results in much poorer accuracy. For instance, the rough imputation of A vs B haplotypes is 98.5% accurate with Immunochip,
but only 71.6% with HumanCore-24 v1.0 (see Table S5 in [the supplement (pdf)](http://www.sciencedirect.com/science/MiamiMultiMediaURL/1-s2.0-S0002929715003699/1-s2.0-S0002929715003699-mmc1.pdf/276895/html/S0002929715003699/c6b310b076753281e67a109d1e3f172a/mmc1.pdf)). 
**TODO: judging from the accuracy of predicting individual KIR loci, the numbers are largely determined by population frequencies (e.g. suppose that KIR2DL1 is rare, then the prediction that it is absent will have high accuracy).
Hence, many of the alternative arrays are not very good for individual KIR CNV perdiction.**

# Imputing HLA type

Several HLA type imputation methods exist. e.g. [HLA\*IMP](https://oxfordhla.well.ox.ac.uk/hla/) and [HLA\*IMP:02](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002877).
HLA\*IMP:02 uses a "haplotype graph" to infer posterior probabilities of HLA alleles (that can then be used for calling). In fact, with some hacking, HLA\*IMP can also be used to infer KIR type.
HLA\*IMP:02 was trained using "Illumina 1.2M" and "Affymetrix Genome-Wide Human SNP Array 6.0" chips.

Other popular methods are [SNP2HLA](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0064683) and
[HIBAG](http://www.nature.com/tpj/journal/v14/n2/full/tpj201318a.html).
HIBAG was trained on SNPs "common to the Illumina 660K platforms".


![SNPs in the Global Screening Array](https://github.com/chvandorp/cmv-genetics/blob/master/illumina-GSA-HLA-KIR-SNPs.png)