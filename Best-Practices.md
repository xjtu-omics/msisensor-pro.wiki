## Best Practices for MSI classification using MSIsensor-pro
### (a) For tumor only samples:

_**1. scan : scan the reference genome to get microsatellites information**_

            msisensor-pro scan -d /path/to/reference.fa -o /path/to/reference.site
        
_**2. baseline : build baseline for tumor only detection**_

            msisensor-pro baseline -d /path/to/reference.site -i /path/to/configure.txt -o /path/to/baseline/directory

_**3. pro : evaluate MSI using single (tumor) sample sequencing data**_

            msisensor-pro pro -d /path/to/baseline/directory/reference_baseline.site -t /path/to/tumor/case1_sorted.bam -o /path/to/output

###    (b) For tumor-normal paired samples:

_**1. scan : scan the reference genome to get microsatellites information**_


            msisensor-pro scan -d /path/to/reference.fa -o /path/to/reference.site

_**2. msi : evaluate MSI using paired tumor-normal sequencing data**_
	    

msisensor-pro msi -d /path/to/reference.site -n /path/to/case1_normal_sorted.bam -t /path/to/case1_tumor_sorted.bam -o /path/to/output




This module scan the reference genome to get microsatellites information. You need to input (-d) a reference file (*.fa or *.fasta), and you will get a microsatellites file (-o) for following analysis. If you use GRCh38.d1.vd1 , you can download the file on out [github](https://github.com/xjtu-omics/MSIsensor-pro) directly.
 






