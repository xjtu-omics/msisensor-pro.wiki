## **1. Reference file**

Reference file is needed in the **_scan_** module, and the version and contig name of reference you used should be in accordance with your bam files. And the reference should be save as uncompressed fastq (fq) format.

## **2. microsatellite file**

Microsatellite file is need in all module of MSIsesnsor-pro,it contain the chromosome, location, repeat unit, repeat unit length, and other information of each microsatellite. 

Example:

      chromosome   location  left_flank_bases  repeat_times  repeat_unit_bases  right_flank_bases    covReads     threshold   supportSamples
      chr1    3633298    1     3    1    2       4     T     AAAAG   AAACA   0.007418   31
      chr1    3780974    1     0    11   221     321   A     ATCTC   CCAAC   0.080981   30
      chr1    3784993    1     0    13   885     758   A     TCTCC   GTTCG   0.007576   18
      chr1    3836468    1     3    24   342     80    T     CCCCG   ACCAA   0.061750   19
      chr1    3872414    1     0    13   834     545   A     TCAAG   GAGAC   0.02842    28
      chr1    4712522    3     20   7    662     421   CCA   GGCCG   CGGCC   0.024391   3

Note: 

1. Columns with *_binary means: binary conversion of DNA bases based on A=00, C=01, G=10, and T=11. 

1. threshold means: the unstable baseline of slippages. It is calculated in baseline module and applied in pro module.

1. supportSamples means: the number of samples with sufficient reads covered.


    




## **3. bam file**

## **4. configure file of baseline module**

## **5.**