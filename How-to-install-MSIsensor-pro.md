
#  Directly using binary version 

      wget https://github.com/xjtu-omics/msisensor-pro/raw/master/binary/msisensor-pro
      chmod +x msisensor-pro 
      export PATH=`pwd`:$PATH

# Install using  bioconda 


      conda install msisensor-pro


# Install Using Docker

       docker pull pengjia1110/msisensor-pro   
       docker run pengjia1110/msisensor-pro msisensor-pro


# Install from source code

## Install the dependencies
   If you want to make MSIsensor-pro by yourself, you need dependent packages including zlib, ncurses and nurses-dev. You may already have these prerequisite packages. If not, you need to run the following code to finish it.

* For Debian or Ubuntu:

      sudo apt-get install libbz2-dev zlib1g-dev libcurl4-openssl-dev libncurses5-dev libncursesw5-dev
  
* For Fedora, CentOS or RHEL

      sudo yum install bzip2-devel xz-devel zlib-devel ncurses-devel ncurses
 
## Build MSIsensor-pro from source code
* colne the repository from our github

      git clone https://github.com/xjtu-omics/msisensor-pro

* make 

      cd msisensor-pro
      ./INSTALL
 
* install

      sudo mv cpp/msisensor-pro /usr/local/bin/








