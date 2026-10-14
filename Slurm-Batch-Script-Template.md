## Generic Template
```bash
#!/bin/bash
#======================================================
# Job name and output files
#======================================================
#SBATCH --job-name=myjob           # Job name
#SBATCH --output=%x_%j.out         # Standard output (%x = job name %j = unique job ID number)
#SBATCH --error=%x_%j.err          # Standard error
#SBATCH --mail-user=NETID@vols.utk.edu # Email address we want
#SBATCH --mail-type=END,FAIL # When do we want it to email us

#======================================================
# Resource requests
#======================================================
#SBATCH --ntasks=1                 # Number of tasks (MPI ranks)
#SBATCH --cpus-per-task=1          # CPUs per task (OpenMP threads)
#SBATCH --nodes=1                  # Number of nodes
#SBATCH --time=02:00:00            # Time limit (HH:MM:SS)
#SBATCH --mem=4G                   # Memory per node

#======================================================
# Partition and QOS (optional - uses defaults if omitted)
#======================================================
#SBATCH --partition=compute       # Partition name
#SBATCH --qos=normal               # Quality of Service

#======================================================
# Environment setup
#======================================================
module purge                       # Clear modules
module load PrgEnv-intel           # Load compiler environment

#======================================================
# Change to submission directory (optional)
#======================================================
cd $SLURM_SUBMIT_DIR

#======================================================
# Run application
#======================================================
./myprogram.exe
```
## GPU Job Template

```bash
#!/bin/bash
#SBATCH --job-name=gpu_job
#SBATCH --output=gpu.out.%j
#SBATCH --error=gpu.err.%j
#SBATCH --ntasks=1
#SBATCH --mem=16G
#SBATCH --time=01:00:00
#SBATCH --partition=gpu
#SBATCH --gres=gpu:a100:1         # Request 1 A100 GPU

module load cuda

./my_cuda_program
```
