## Best Practices for MSI classification using MSIsensor-pro
### (a) For tumor only samples:

_**1. scan : scan the reference genome to get microsatellites information**_

          msisensor-pro scan -d /path/to/reference.fa -o /path/to/reference.list


This module scan the reference genome to get microsatellites information. You need to input (-d) a reference file (*.fa or *.fasta), and you will get a microsatellites file (-o) for following analysis. If you use GRCh38.d1.vd1 , you can download the file on out [github](https://github.com/xjtu-omics/MSIsensor-pro) directly. 

The output file reference.list:

     chromosome      location        repeat_unit_length     repeat_unit_binary    repeat_times    left_flank_binary     right_flank_binary      repeat_unit_bases      left_flank_bases       right_flank_bases
     1       10485   4       149     3       150     685     GCCC    AGCCG   GGGTC
     1       10629   2       9       3       258     409     GC      CAAAG   CGCGC
     1       10652   2       2       3       665     614     AG      GGCGC   GCGCG
     1       10658   2       9       3       546     409     GC      GAGAG   CGCGC
     1       10681   2       2       3       665     614     AG      GGCGC   GCGCG

        
_**2. baseline : build baseline for tumor only detection**_

          msisensor-pro baseline -d /path/to/reference.site -i /path/to/configure.txt -o /path/to/baseline/directory

This module just build baseline for 

_**3. pro : evaluate MSI using single (tumor) sample sequencing data**_

          msisensor-pro pro -d /path/to/baseline/directory/reference_baseline.site -t /path/to/tumor/case1_sorted.bam -o /path/to/output

###    (b) For tumor-normal paired samples:

_**1. scan : scan the reference genome to get microsatellites information**_


          msisensor-pro scan -d /path/to/reference.fa -o /path/to/reference.site

_**2. msi : evaluate MSI using paired tumor-normal sequencing data**_
	    

          msisensor-pro msi -d /path/to/reference.site -n /path/to/case1_normal_sorted.bam -t /path/to/case1_tumor_sorted.bam -o /path/to/output




 






