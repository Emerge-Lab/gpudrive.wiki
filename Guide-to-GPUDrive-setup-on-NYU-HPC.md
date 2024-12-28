## 🧱 Installation (first time only)

### Step 1: Clone the repository
Clone the `gpudrive` repository into your `/home/$USER` directory ([info on HPC directories and data management](https://sites.google.com/nyu.edu/nyu-hpc/hpc-systems/hpc-storage/data-management)).

```bash
git clone --recursive https://github.com/Emerge-Lab/gpudrive.git
```

### Step 2: Navigate to repository
Move into the cloned repository folder:

```bash
cd gpudrive
```

### Step 3: Set up overlay image

- Create a directory for overlay files in the `scratch` directory:

```bash
mkdir -p /scratch/$USER/images/gpudrive
cd /scratch/$USER/images/gpudrive
```

- Copy and decompress the overlay image:
   
```bash
cp /scratch/work/public/overlay-fs-ext3/overlay-50G-10M.ext3.gz .
gunzip overlay-50G-10M.ext3.gz
```

This may take a couple of minutes.

- 3. Verify the decompressed overlay image exists:

```bash
ls /scratch/$USER/images/gpudrive
```

<details>
<summary>What if I want to use a different overlay image?</summary>

To explore all available overlay images:
```bash
ls -l /scratch/work/public/overlay-fs-ext3/
```

</details>


### Step 4: Request a GPU

```bash
srun --nodes=1 --tasks-per-node=1 --cpus-per-task=1 --mem=10GB --gres=gpu:1 \
--time=1:00:00 --account=<ASK> --pty /bin/bash
```
Ouput:
```bash
>>> srun: job XXXXXXX queued and waiting for resources
>>> srun: job XXXXXXX has been allocated resources
```

You will see something like:
```bash
[08:33:52 Wed Dec 25 2024] username@ga021.hpc.nyu.edu ~/gpudrive
```

Ask Eugene for your account code if you don't have one yet.

### Step 5: Launch Singularity container

Navigate back to main repo:
```bash
cd /home/$USER/gpudrive
```

Run the following to start the container with GPU support and the overlay image:
```bash
singularity exec --nv --overlay /scratch/$USER/images/gpudrive/overlay-50G-10M.ext3:rw \
/scratch/work/public/singularity/cuda12.2.2-cudnn8.9.4-devel-ubuntu22.04.3.sif /bin/bash
```

You should see:
```bash
Singularity> 
```

---

> Details on Sinularity and overlay images on NYU HPC [here](https://sites.google.com/nyu.edu/nyu-hpc/hpc-systems/greene/software/singularity-with-miniconda).

---


### Step 6: Set up Python environment

- Inside the Singularity container, create a virtual environment:

- One-off step: Create conda environment with Python 3.11
```bash
conda env create -f environment.yml
```

Why use conda? Currently, conda is the only way to use a Python version > 3.8.6 on the NYU HPC without Docker. 

- Activate conda environment
```bash
conda activate gpudrive
```

Now you should see:
```bash
(/scratch/username/.conda/gpudrive) Singularity>
```

### Step 7: Set up GPUDrive

We use the manual install option to set up GPUDrive, see the README for details.

```bash
poetry install
```

If successful, you'll see

```bash
[100%] Linking CXX executable my_tests
[100%] Built target my_tests
```

### Step 8: Verify installation

Launch Python:
```bash
python3
```
Then run:
```python
import gpudrive
```

If there are no errors, the installation was successful!

### Using `wandb`, `pufferlib` and running experiments

<details>
<summary>Set up Weights and Biases</summary>

0. [Create `wandb` account and authorize](https://docs.wandb.ai/quickstart/)

1. Set trusted certificates

```bash
export SSL_CERT_FILE=$(python -m certifi)
export REQUESTS_CA_BUNDLE=$(python -m certifi)
```
</details>

<details>
<summary>Set up Pufferlib</summary>

Install PufferLib with SSL Certificate Fixes

1. **Update Certifi Package**  
Ensure the `certifi` package (provides root certificates) is up-to-date:  
```bash
pip install --upgrade certifi
```  
**Why?**  
Keeps SSL certificates current to avoid issues with secure connections.

2. **Set Trusted Certificates Manually (if needed)**  
Explicitly set the certificate bundle:  
```bash
export SSL_CERT_FILE=$(python -m certifi)
export REQUESTS_CA_BUNDLE=$(python -m certifi)
```  

3. Install pufferlib
```bash
pip install git+https://github.com/PufferAI/PufferLib.git@gpudrive
```

</details>

<details>
<summary>Run Self-Play PPO</summary>

Use the `--help` command to see the CLI configurable arguments:

```bash
Singularity> python baselines/ippo/ippo_pufferlib.py --help
                                                                                                                                                               
 Usage: ippo_pufferlib.py [OPTIONS] [CONFIG_PATH]                                                                                                              
                                                                                                                                                               
 Run PPO training with the given configuration.                                                                                                                
                                                                                                                                                               
╭─ Arguments ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│   config_path      [CONFIG_PATH]  The path to the default configuration file [default: baselines/ippo/config/ippo_ff_puffer.yaml]                           │
╰─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Options ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --collision-weight              FLOAT    The weight for collision penalty [default: None]                                                                   │
│ --off-road-weight               FLOAT    The weight for off-road penalty [default: None]                                                                    │
│ --goal-achieved-weight          FLOAT    The weight for goal-achieved reward [default: None]                                                                │
│ --dist-to-goal-threshold        FLOAT    The distance threshold for goal-achieved [default: None]                                                           │
│ --sampling-seed                 INTEGER  The seed for sampling scenes [default: None]                                                                       │
│ --obs-radius                    FLOAT    The radius for the observation [default: None]                                                                     │
│ --learning-rate                 FLOAT    The learning rate for training [default: None]                                                                     │
│ --resample-scenes               INTEGER  Whether to resample scenes during training; 0 or 1 [default: None]                                                 │
│ --resample-interval             INTEGER  The interval for resampling scenes [default: None]                                                                 │
│ --install-completion                     Install completion for the current shell.                                                                          │
│ --show-completion                        Show completion for the current shell, to copy it or customize the installation.                                   │
│ --help                                   Show this message and exit.                                                                                        │
╰─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

</details>



## ⚡️ Usage | Interactive node

---

> [What is an interactive job and when should I use it](https://sites.google.com/nyu.edu/nyu-hpc/training-support/tutorials/slurm-tutorial)?

---

In short, use interactive nodes for code development and testing.

Steps:

1. Request an interactive compute node, e.g:
```bash
srun --nodes=1 --tasks-per-node=1 --cpus-per-task=1 --mem=10GB --gres=gpu:1 \
--time=1:00:00 --account=<account_number> --pty /bin/bash
```
Replace `<account_number>` with your project number.

2. Navigate to repository:
```bash
cd /home/$USER/gpudrive
```

3. Launch the Singularity image:

```bash
singularity exec --nv --overlay /scratch/$USER/images/gpudrive/overlay-50G-10M.ext3:ro \
/scratch/work/public/singularity/cuda12.2.2-cudnn8.9.4-devel-ubuntu22.04.3.sif /bin/bash
```

4. Activate the virtual environment:
```bash
conda activate gpudrive 
```

5. Run experiments!

To run the Pufferlib PPO implementation, install Puffer first (not in requirements.yaml)

```bash
pip install git+https://github.com/PufferAI/PufferLib.git@gpudrive
```
 

```python
python baselines/ippo/ippo_pufferlib.py
```

## 🚀 Usage | `sbatch` 

---
> [What is sbatch and when should I use it?](https://sites.google.com/nyu.edu/nyu-hpc/training-support/tutorials/slurm-tutorial#h.co8lqnf1phnh)
---

In short, use `sbatch` for large runs, such as hyperparameter sweeps. 

Steps:

0. [Optional] Define run configurations and hyperparameters to sweep over in [`generate_sbatch.py`](https://github.com/Emerge-Lab/gpudrive/blob/dev/examples/experiments/generate_sbatch.py). Running it stores an sbatch script.

```bash
python examples/experiments/scripts/generate_sbatch.py
```

1. Submit sbatch jobs using

```bash
sbatch <your_sbatch_script>.sh
```

Through the use of [job arrays](https://sites.google.com/nyu.edu/nyu-hpc/training-support/general-hpc-topics/slurm-submitting-jobs#h.edwy8r30ukfj), all the specified runs are launched at once.


## Help 

--- 
> Do you encounter issues with one of the steps outlined above? Please reach out in the Emerge lab `#code-help` channel!
---