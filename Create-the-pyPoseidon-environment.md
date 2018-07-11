This step includes the creation of a specific environment that pyPoseidon will use. This is done by simply typing 

* conda env create -f environment.yml

where the file environment.yml is in pyPoseidon repo. This file defines all the required packages and can be used to recreate the env on demand. 

The env is called pyPoseidon and once the command is executed one can check the existence of it by typing 

* conda env list

In order to use the environment in Jupyter/Jypyterlab we need to create the kernel and add it to the available kernels in Jupyter. Thus the following steps are optional.

Activate the environment by typing 

* source activate pyPoseidon

We can now start using pyPoseidon in script mode. 

For using the environment in Jupyter notebooks use

* conda config --add channels conda-forge
* conda install ipykernel
* python -m ipykernel install --name pyPoseidon

In order to test the above step open a new terminal window. Start your Jupyter/Jupyterlab env by typing 

* jupyter notebook 

or

* jupyter lab


On the kernel menu you should see the availability of the pyPoseidon kernel.

 
