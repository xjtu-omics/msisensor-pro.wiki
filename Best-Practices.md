## Best Practices for MSI classification using MSIsensor-pro
### (a) For tumor only samples:

_**1. scan : scan the reference genome to get microsatellites information**_

          msisensor-pro scan -d /path/to/reference.fa -o /path/to/reference.list


This module scans the reference genome to get microsatellites information. You need to input (-d) a reference file (*.fa or *.fasta), and you will get a microsatellites file (-o) for following analysis. If you use GRCh38.d1.vd1 , you can download the file on out [github](https://github.com/xjtu-omics/MSIsensor-pro) directly. 



        
_**2. baseline : build baseline for tumor only detection**_

          msisensor-pro baseline -d /path/to/reference.list -i /path/to/configure.txt -o /path/to/baseline/directory

This module builds baseline for the input microsatellites (-d) from the _**scan**_ module output or our github. You also need to offer some normal sample sequence data (-i，click [here](https://github.com/xjtu-omics/msisensor-pro/wiki/Files-format#4-configure-file-of-baseline-module) for more detail about configure file) from the sample sequencing center or platform and the output directory (-o).

_**3. pro : evaluate MSI using single (tumor) sample sequencing data**_

          msisensor-pro pro -d /path/to/baseline/directory/reference_baseline.list -t /path/to/tumor/case1_sorted.bam -o /path/to/output

This module scores the MSI using the tumor only sequence data. You need to offer the microsatellites with baseline (-d) from the _**baseline**_ module or out github (GRCh38.d1.vd1 ), the aligned sequencing file (-t) and the output prefix (-o).


###    (b) For tumor-normal paired samples:

_**1. scan : scan the reference genome to get microsatellites information**_


          msisensor-pro scan -d /path/to/reference.fa -o /path/to/reference.site

This module scans the reference genome to get microsatellites information. You need to input (-d) a reference file (*.fa or *.fasta), and you will get a microsatellites file (-o) for following analysis. If you use GRCh38.d1.vd1 , you can download the file on out [github](https://github.com/xjtu-omics/MSIsensor-pro) directly. 

_**2. msi : evaluate MSI using paired tumor-normal sequencing data**_
	    

          msisensor-pro msi -d /path/to/reference.site -n /path/to/case1_normal_sorted.bam -t /path/to/case1_tumor_sorted.bam -o /path/to/output

This module scores the MSI using the tumor-normal paired sequeuence data. You need to offer the microsatellites (-d) from the _**scan**_ module or our github (GRCh38.d1.vd1 ), the aligned sequencing file (-t ,-o ) and the output prefix (-o).



 






