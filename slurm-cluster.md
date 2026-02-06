# setup
- email paul and ask for access
- copy your project files to a folder in gpfs
- connect via ssh from a terminal (cmd / powershell):  ssh <username>@slurm.mpibr.local



# running scripts
- make a bash script (e.g. myjob.sh)
- sbatch myjob.sh

## script format
#!/bin/bash -l

#SBATCH --partition=cpus  # cpus/gpus
#SBATCH --output=local_outputs_logs/joblog_out_%j.txt
#SBATCH --error=local_outputs_logs/joblog_err_%j.txt
#SBATCH --job-name=great_job # a name for the queue
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=24 # don't exceed number of cpus in the remote machine
#SBATCH --mem=128G # don't exceed RAM of remote machine
#SBATCH --time=10:00:00 # don't just put 365 days here. but too little and it will crash - time out
##SBATCH --mail-type=END,FAIL,TIME_LIMIT # email a message to youself when it crashes or finishes
#SBATCH --mail-user=username.familyname@brain.mpg.de # email address

path_project=/gpfs/stem/data/project_hierarchy/code/cluster_uvs/Project_hierarchy_stem
script_to_run=${path_project}/preprocessing/preprocess_all_CLI.py

# ---------- Threading hygiene ----------
export OMP_NUM_THREADS=1
export MKL_NUM_THREADS=1
export OPENBLAS_NUM_THREADS=1
export NUMEXPR_NUM_THREADS=1


if using UV:
# ---------- uv setup ----------
export PATH="$HOME/.local/bin:$PATH"
export UV_CACHE_DIR="/gpfs/stem/data/project_hierarchy/code/cluster_uvs/.uv_cache"
export PREPROCESS_PATH="/gpfs/stem/data/project_hierarchy/code/cluster_uvs/Project_hierarchy_stem/preprocessing"
export PYTHONPATH="${path_project}/preprocessing:${path_project}/Analysis/shahaf_PSTHs:${path_project}/lib:${path_project}:${PYTHONPATH:-}"
echo "Activating uv environment..."
source .venv/bin/activate
echo "Installing movement..."

uv sync --no-install-project

# ---------- Run script ----------
echo "=============================================="
echo "Running: ${script_to_run}"
echo "Start time: $(date)"
echo "=============================================="
# Run the script and capture output
  LOG_FILE="local_outputs_logs/error_log_${SLURM_JOB_ID}.txt"




# Build the command with arguments
# Note: -f (log-folder) uses cross-platform default from script if not specified
.venv/bin/python "${script_to_run}"

exit_code=${PIPESTATUS[0]}

# ---------- Log results ----------
echo "=============================================="
echo "Job finished: $(date)"
echo "Exit code: ${exit_code}"
echo "=============================================="


# checking queue
- check queue: squeue
- check queue every second: watch -n 1 'squeue'
- check only your user's jobs: watch -n 1 'squeue -u $USER -t RUNNING,PENDING'
- check GPU model on each machine: sinfo -o "%N %G %T %m %C"


