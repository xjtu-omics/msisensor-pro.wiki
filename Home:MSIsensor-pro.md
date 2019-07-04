Welcome to the MSIsensor-pro wiki!

## General introduction



## Usage:

        msisensor-pro <command> [options]


## commands:

         scan scan the reference genome to get microsatellites information (from msisensor)

	 baseline build baseline for tumor only detection

	 msi evaluate MSI using paired tumor-normal sequencing data (from msisensor)

	 pro evaluate MSI using single (tumor) sample sequencing data 





#### commands:

scan            scan homopolymers and miscrosatelites
    msi             msi scoring



## Best Practices
### (a) For tumor only samples:

       1. scan : scan the reference genome to get microsatellites information
            msisensor-pro scan -d /path/to/reference.fa -o /path/to/reference.site
        
       2. baseline : build baseline for tumor only detection
            msisensor-pro baseline -d /path/to/reference.site -i /path/to/configure.txt -o /path/to/baseline/directory

       3. pro : evaluate MSI using single (tumor) sample sequencing data
            msisensor-pro pro -d /path/to/baseline/directory/reference_baseline.site -t /path/to/tumor/case1_sorted.bam -o /path/to/output

###    (b) For tumor-normal paired samples:

       1. scan : scan the reference genome to get microsatellites information
            msisensor-pro scan -d /path/to/reference.fa -o /path/to/reference.site

       2. msi : evaluate MSI using paired tumor-normal sequencing data 
	    msisensor-pro msi -d /path/to/reference.site -n /path/to/case1_normal_sorted.bam -t /path/to/case1_tumor_sorted.bam -o /path/to/output




 














