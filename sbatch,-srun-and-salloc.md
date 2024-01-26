On a cluster, only **1 core and 256 MB of memory** are reserved by default.

In most cases, your program requires a large memory and multiple cores to complete. 1 core and 256 MB of memory are obviously not enough.

Your program will be killed when it requires more resource than what you have.


This is quite different than working on your laptop. Its performance has a cap and it is determined by the number of cores of your cpu, the number of cpus and etc. On a cluster, you need to specify the amount of resource before you run a program. REMEMBER, we are sharing a sponsor with other labs. So you should be careful when you are requesting resources. Because all the accounts are sharing one job scheduler. Other people have to wait to run their jobs if someone request a large amount of resources. 

**Please request a node with appropriate amount of resources!**
It is hard to estimate how much resource you will need to run a program. But there are multiple ways to optimize the computation. I will discuss it after you are familiar with submitting a job.


There are 3 ways to submit a job. Here is a summary:
* sbatch - submit a job to the scheduler. **non-interactive**
* salloc - start a session in your current window. you can run programs with requested resources. **interactive**
* srun - submit a job in your current window. you can view the progress of your program. **non-interactive**
## sbatch
this command can be done in multiple ways.
### 1. Prepare a bash script file with options described in the script

the example script can be found [here](https://github.com/gan-orlab/tutorials/blob/main/sbatch_gwas_example.sh)

and the job can be submitted by 

`sbatch sbatch_gwas_example.sh`

here is the screenshot for the options
* --time: time limit = 6 hours (the program is killed when it exceeds the time limit and this can't be extended when the job is running)
* --account: associated sponsor =  def-grouleau 
* --output: path to your log file = GWAS_ABCD_main_smri_vol_scs_wholeb.out
* --mem: maximum memory = 80GB
* --cpus-per-task: number of cpus = 20
* --mail-user: an email will be sent to the email address when there is an update of the status specified below.
* --mail-type=ALL: **all** notifications will be sent to the email address (the job begins; the job is completed; there is an error and etc...).

![image](https://github.com/gan-orlab/tutorials/assets/128440325/78e77491-ac0f-4afb-a9b4-7bfccdce84b1)

**Tips**
* the priority of your jobs depends on how much resources you request (e.g. time, cpus and memory). the more resource you request, the less priority you will have. 
* it is hard to estime how much resource you will need. there are fluctuation in the memory usuage. And the program is killed when the memory usage exceeds the limit. So please request a **reasonable** amount. 
* For large dataset, filter it (variants and samples) and then proceed with your analysis. 
* **gpu usage and machine learning related jobs are exceptions**

***

Here is a reference for small, medium and large jobs (for cohorts with sample size less than ~4k)
* small: 4g and 1 cpu
* medium: 12g and 3 cpus
* large: 40g and 10 cpus

### 2. Prepare a bash script file without options 
You can also skip the options in the script file and specify them in the sbatch command

for example, there are only commands in the [file](https://github.com/gan-orlab/tutorials/blob/main/sbatch_gwas_example2.sh)

the following command can submit the job to the job scheduler with 10g memory, 2 cpus and time limit of 3 hours.

`sbatch -c 2 --mem=10g -t 3:0:0 --account=def-grouleau --out GWAS_ABCD_main_smri_vol_scs_wholeb.out`

### 3. Prepare a bash script
I personally prefer this way to submit jobs because I don't have to create sbatch files. especially when the goal is simple (like filtering variants from the data).

**the command variable below is written in one line**

`command="module load StdEnv/2020 plink/2.00-10252019-avx2 && file=/home/liulang/scratch/genotype/ABCD/imputed/soft_calls/GWAS_QC/ABCD_all.QC`
`plink2 --bfile $file --memory 160000 --glm hide-covar cols=+a1freq --covar-variance-standardize --pheno ../phenotype/ABCD_phenotype_all_normalized_visit1.tsv --pheno-name smri_vol_scs_wholeb --covar ../phenotype/ABCD_covariate_visit1.tsv --covar-name interview_age,sex,pc1,pc2,pc3,pc4,pc5,pc6,pc7,pc8,pc9,pc10 --out ../GWAS_result/visit1/BASE/ABCD_smri_vol_scs_wholeb"`

Then we utilize --wrap to submit the job with 2 cpus, 10gb and time limits of 3 hours

`sbatch -c 2 --mem=10g -t 3:0:0 --wrap "$command" --account=def-grouleau --out GWAS_ABCD_main_smri_vol_scs_wholeb.out`

## salloc
use salloc for small and quick tasks. this will create an interactive node which you can perform your tasks with assigned resources.
