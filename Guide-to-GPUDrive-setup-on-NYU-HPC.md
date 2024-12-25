## ⚡️ Usage 

TODO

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

- 1. Create a directory for overlay files:

```bash
mkdir -p /home/$USER/gpudrive/integrations/hpc
cd /home/$USER/gpudrive/integrations/hpc
```
- 2. Copy and decompress the overlay image:
   
```bash
cp /scratch/work/public/overlay-fs-ext3/overlay-10GB-400K.ext3.gz .
gunzip overlay-10GB-400K.ext3.gz
```

This may take a couple of minutes, depending on the size of the overlay image.

Note: There are other overlay images that should work fine as well. 


- 3. Verify the decompressed overlay image exists:

```bash
ls /home/$USER/gpudrive/integrations/hpc
```

### Step 4: Launch Singularity container

Run the following to start the container with GPU support and the overlay image:

```bash
cd ../..
```

```bash
singularity exec --nv --overlay /home/$USER/gpudrive/integrations/hpc/overlay-10GB-400K.ext3:rw \
/scratch/work/public/singularity/cuda12.2.2-cudnn8.9.4-devel-ubuntu22.04.3.sif /bin/bash
```

you will see:
```bash
Singularity> 
```

---

> Details on Sinularity and overlay images on NYU HPC [here](https://sites.google.com/nyu.edu/nyu-hpc/hpc-systems/greene/software/singularity-with-miniconda).

---

### Step 5: Set up Python environment

1. Inside the Singularity container, create a virtual environment:

```bash
python3 -m venv .venv
```

2. Activate the virtual environment:

```bash
source .venv/bin/activate
```

### Step 6: Build GPUDrive

For detailed instructions, see the GPUDrive README. Here we use the manual install option.

1. Build C++ codebase:
Inside the `gpudrive` folder, do:
```bash
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j 32 # cores to build with, e.g. 32
cd ..
```

error

```
(.venv) Singularity> cmake .. -DCMAKE_BUILD_TYPE=Release
CMake Error at CMakeLists.txt:4 (include):
  include could not find requested file:

    /home/dc4971/gpudrive/external/madrona/cmake/madrona_init.cmake


-- The C compiler identification is GNU 11.4.0
-- The CXX compiler identification is GNU 11.4.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
CMake Error at CMakeLists.txt:8 (include):
  include could not find requested file:

    setup


CMake Error at CMakeLists.txt:9 (include):
  include could not find requested file:

    dependencies






CMake Error at external/CMakeLists.txt:1 (set):
  Maximum recursion depth of 1000 exceeded


-- Configuring incomplete, errors occurred!
See also "/home/dc4971/gpudrive/build/CMakeFiles/CMakeOutput.log".
```


2. 

### Step 7: Verify Installation
1. Exit the Singularity container:

```bash
exit
```

2. Relaunch the container using the same command as in Step 4.

3. Inside the container, activate the virtual environment:

```bash
source .venv/bin/activate
```

4. Verify the GPUDrive installation:

```python
# Launch Python
python
# Check GPUDrive import
>>> import gpudrive
```

If there are no errors, the installation is successful.

### Usage

1. Request an interactive compute node:
   ```bash
   srun --nodes=1 --tasks-per-node=1 --cpus-per-task=1 --mem=10GB --gres=gpu:1 \
   --time=1:00:00 --partition=<gpu_partition> --pty /bin/bash
   ```
   Replace `<gpu_partition>` with the appropriate partition (e.g., `short`, `gpu`).

2. Navigate to the repository:
   ```bash
   cd /scratch/$USER/gpudrive
   ```

3. Launch the Singularity image:
   ```bash
   bash ./scripts/hpc/launch_image.sh
   ```

4. Activate the virtual environment:
   ```bash
   source .venv/bin/activate
   ```

---

Navigate to the repo:
```shell
cd /scratch/$USER/gpudrive
```

Launch the Singularity image:
```shell
bash ./scripts/hpc/launch_image.sh
```

Activate the Python virtual environment:
```shell
source .venv/bin/activate
```