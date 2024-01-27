You may have background in programming (Python, C, R and etc...)

you may know there are third-party packages/libraries when you need to run certain programs on Python/R. (eg. pandas, matplotlib, dplyr, tidyverse....)

and some programs requires you to have a specific version of Python/R (Python 3.8, Python 2.7.....)

version control is an annoying and complicated topic in programming.

To simplify this, `module` feature is implemented in Compute Canada. please see this [reference](https://docs.alliancecan.ca/wiki/Utiliser_des_modules/en) for more information

Basically, before you run any programs, you should go through the following steps:
1. check the version of your program you are gonna run.
2. see if this program is available in Compute canda by searching in this [link](https://docs.alliancecan.ca/wiki/Available_software)
3. use `module` command to `spider` the requirements of loading the module you are looking for.
3. use `module` command to `load` all modules

For example:

## Python 
Python/3.8.10 requires StdEnv/2020
 
![image](https://github.com/gan-orlab/tutorials/assets/128440325/4fc9f60c-ba42-4843-9b40-fe21796bbe89)

so you need to type the following command to get Python/3.8.10
`module load StdEnv/2020 Python/3.8.10`

And this Python doesn't not come with any package. so you can't import any third-party packages (e.g. pandas, matplotlib and numpy)

So you should do 
`module load StdEnv/2020 scipy-stack/2020a Python/3.8.10` instead. scipy-stack is a module containing Python packages. Its information can be found in this [link](https://docs.alliancecan.ca/wiki/Available_software).


Some Python packages are not load installed in a module. but they are still available on [wheels](https://docs.alliancecan.ca/wiki/Available_Python_wheels). You can check if the packages you are looking for by reading the documentation or simply type the command as the following
avail_wheels [package_name]

![image](https://github.com/gan-orlab/tutorials/assets/128440325/de7dabb5-29ea-46a0-8e49-9d51c2f59dfb)

## when the desired packages are on the wheels.


`pip install [package_name] --no-index` # this will install packages from the wheel locally.


## when the desired packages are not on the wheels.


create a virtual environment for your project (I recommend you all to create one for each project). [reference](https://docs.alliancecan.ca/wiki/Python#Creating_and_using_a_virtual_environment)
> in some cases, virtual environment doesn't work well. you can check documentation of docker/singularity to build a container ( this topic is beyond the level of basic so I won't discuss it here)
### setup environment (**dont do this in a node!**)
1. load desired modules 
2. create a virtual environment 
3. activate it 
4. install python packages
### run your program in this environment
0. request a node (explained in the next tutorial)
1. load desired modules 
2. activate your virtual environment
3. run your jobs

## R
Compute Canada also prepares modules for R software and its packages. the workflow of running an R script is similar to the steps above. 

for example:
`module load StdEnv/2020  gcc/9.3.0 r-bundle-bioconductor/3.14 r/4.1.2`

r-bundle-bioconductor contains all commoon R packages bioinformaticians usually use. For more information, please see this [link](https://docs.alliancecan.ca/wiki/Available_software) and expand the table of r-bundle-bioconductor. check if the packages you are looking  for are in this bundle. (dplyr is on it)

gcc/9.30 and StdEnv/2020 are required to be loaded for r-bundle-bioconductor/3.14 and r/4.1.2.


**when the R packages are not on r-bundle-bioconductor**
you can install them in your home folder.
### setup environment (**dont do this in a node!**)
1. load desired modules 
2. create a virtual environment and activate it (optional if the package is not specific to an R version)
3. install R packages ([reference](https://docs.alliancecan.ca/wiki/R/en#Installing_R_packages))
### run your program in this environment
0. request a node (explained in the next tutorial)
1. load desired modules 
2. activate your virtual environment (optional)
3. run your Rscript



## MATLAB

I don't use MATLAB on Compute Canada. But the steps to run MATLAB script is similar to Python and R.
For more information, please check the [link](https://docs.alliancecan.ca/wiki/MATLAB)

 


