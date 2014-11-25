# Installing Topographica 0.9.8-1

## Linux

Tested: 
* 2014/11/25 on 64-bit Ubuntu 12.04.5
* 2014/11/12 on 64-bit DICE (SL 6.5)
* 2014/11/12 on 64-bit Ubuntu 14.04
* 2014/11/12 on 32-bit Ubuntu 10.04 (using Anaconda-2.0.1-Linux-x86.sh)

Self-contained environment in a writeable location (here ~/topo-env):

    wget http://repo.continuum.io/archive/Anaconda-2.1.0-Linux-x86_64.sh
    chmod +x ./Anaconda-2.1.0-Linux-x86_64.sh
    ./Anaconda-2.1.0-Linux-x86_64.sh -b -p ~/topo-env
    export PATH=~/topo-env:~/topo-env/bin:${PATH}
    conda install --yes numpy=1.8 matplotlib scipy
    conda install --yes --channel https://conda.binstar.org/oarodriguez gmpy
    pip install topographica==0.9.8-1


## Ubuntu 12.04.5 LTS

Tested: 
* 2014/11/25 on a 64-bit machine.

Required dependencies:

    sudo apt-get install python-pip python-dev python-tk python-imaging-tk

Recommended additional dependencies:

    sudo apt-get install ipython python-gmpy python-matplotlib python-scipy

Install topographica into system:    

    sudo pip install topographica

Or install for only your user (~/.local/bin should be on your PATH):

    pip install --user topographica


