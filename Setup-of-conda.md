The best way to install and explore pyPoseidon is by using conda (see here https://conda.io/docs/intro.html).

This way a local self-contained installation in a user-specified location can be used to explore the framework. This provides a cross-platform solution that can be replicated on-demand in a matter of minutes. Conda provides additional functionality beyond python that will be explored later.  

Download the Miniconda installer (python > 3.6) for your system from https://conda.io/miniconda.html

Install Miniconda following the instructions here https://conda.io/docs/user-guide/install/index.html

Once your conda is installed, check with 'which conda' from your terminal. It should match the path that you have used during the installation of miniconda.

As a general rule, we use the conda-forge channel for deplpying packages since it is more up-to-date. To set this we add it to the channels with 'conda config --add channels conda-forge'. This is not restrictive and indeed additional channels can be used. 

Install Jupyter with 'conda install jupyter'. Additional you can install jupyterlab with 'conda install jupyterlab'
 
Now you have a python3 base environment with jupyter support. This way we are up to speed with the latest development of conda and jupyter. This is pertinent because we will run jupyter from this base env while loading as additional kernels all the other environments. 

To update conda use 'conda update -n base conda' from this base environment. 
