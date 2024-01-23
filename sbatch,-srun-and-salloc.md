On a cluster, only **1 core and 256 MB of memory** are reserved by default.

In most cases, your program requires a large memory and multiple cores to complete. 1 core and 256 MB of memory are obviously not enough.

Your program will be killed when it requires more resource than what you have.


This is quite different than working on your laptop. Its performance has a cap and it is determined by the number of cores of your cpu, the number of cpus and etc. On a cluster, you need to specify the amount of resource before you run a program. REMEMBER, we are sharing a sponsor with other labs. So you should be careful when you are requesting resources. Because all the accounts are sharing one job scheduler. Other people have to wait to run their jobs if someone request a large amount of resources. 

**Please request a node with appropriate amount of resources!**
It is hard to estimate how much resource you will need to run a program. But there are multiple ways to optimize the computation. I will discuss it after you are familiar with submitting a job.


There are 3 ways to submit a job. Here is a summary:
* sbatch - submit a job to the scheduler. non-interactive
* salloc - start a session in your current window. you can run programs with requested resources. interactive
* srun - submit a job in your current window. you can view the progress of your program. non-interactive
## sbatch
this command can be done in multiple ways.
### 1. Prepare a bash script file with options described in the script
### 2. Prepare a bash script file without options 
### 3. Prepare a bash script