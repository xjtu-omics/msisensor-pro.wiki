## How to install MSIsensor-pro

### Install from source code


**Install the dependencies(zlib1g-dev libncurses5-dev libncursesw5-dev)**


You may already have these prerequisite packages. If not, you need to run the following code to finish it.

For Debian or Ubuntu:

     sudo apt-get install zlib1g-dev libncurses5-dev libncursesw5-dev

For Fedora, CentOS or RHEL

     sudo yum install zlib-devel ncurses-devel ncurses

**Build MSIsensor-pro from source code**

     git clone https://github.com/xjtu-omics/MSIsensor-pro
     cd MSIsensor-pro
     make

     sudo mv msisensor /usr/local/bin/






