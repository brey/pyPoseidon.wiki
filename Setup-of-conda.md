The best way to install and explore pyPoseidon is by using conda (see here https://conda.io/docs/intro.html).

This way a local 

Download the Miniconda installer (python > 3.6) for your system from https://conda.io/miniconda.html

Install Miniconda following the instructions here https://conda.io/docs/user-guide/install/index.html

Once your conda is installed, check with 'which conda' from your terminal. It should match the path that you have used during the installation of miniconda.

Install Jupyter with 'conda install jupyter'.

Now you have a python3 base environment with jupyter support. This way we are up to speed with the latest development of conda and jupyter. This is pertinent because we will run jupyter from this base env while loading as additional kernels all the other environments. 

To update conda use 'conda update -n base conda' from this base environment. 

 