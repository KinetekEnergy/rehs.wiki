# Create a JupyterLab Session

## Galyleo

We will launch a JupyterLab on Expanse with [galyleo](https://github.com/mkandes/galyleo).

Put the location of galyleo in the path environment variable. You can add it do your .bashrc so it's always present.

```bash
export PATH="/cm/shared/apps/sdsc/galyleo:${PATH}"
```

## Conda

See the Conda guide for installing conda. We will use the following YAML file:

```yml
name: mlcflow-dev

channels:
  - conda-forge
  - nvidia

dependencies:
  - python=3.9
  - pip
  - jupyterlab
  - cudatoolkit=11.8
  - cudnn
  - nvidia::cuda
  - numpy=1.26.4
  - mlcflow
  - mlc-scripts
```

Save it as `mlcflow-dev.yaml`. 

Make sure to put this in your home directory. You can check where your home directory is by doing `echo $HOME` and then switching to that directory (hint: type `pwd` to see where you are currently at).

Run the following command to create the JupyterLab environment:

```bash
galyleo launch --account <your account> --partition gpu-debug --cpus 10 --memory 92 --gpus 1 --time-limit 00:30:00 --conda-yml mlcflow-dev.yaml
```

Make sure to replace `<your account>` with your actual account username.

Open the URL it gives you in your browser.

### Conda Verification

Check your conda environments:

```bash
conda env list
```

Enter the `mlcflow-dev` environment:

```bash
conda activate mlcflow-dev
```

Check the installed packages:

```bash
conda list
```

## Tips

- Use JupyterLab's terminal app to run commands within your conda environment (ex: `pip install mlcflow`).
- You can install more things in conda if needed
- If you need to start from scratch, you can close the JupyterLab session and change the YAML file. Then, start a new session and it will rebuild the environment.

# Set up MLCFlow

Make sure you are in the `mlcflow-dev` conda environment.

Install MLCFlow:

```bash
pip install mlcflow
```

# Run MLPerf Benchmarks w/MLCFlow

Install dependencies with `mlcr`:

```bash
pip install mlc-scripts
mlcr install,python-venv --name=mlperf
```

When asked to select the python path, make sure to select the one which is in the mlcflow-dev conda environment. It will probably be something like `/scratch/<user>/<job_###>/miniconda3/envs/mlcflow-dev/bin/python3`.

```bash
pip install mlcflow
export MLC_SCRIPT_EXTRA_CMD="--adr.python.name=mlperf"
export MLC_REPOS="${SLURM_TMPDIR}"
mlc run script --tags="get,python,python3,get-python,get-python3,_custom-path.$(which python)"
```

# Verify With a Test Command

Run the following example command to see if everything works:

```bash
mlcr run-mlperf,inference,_find-performance,_full,_r5.0-dev \
--model=resnet50 \
--implementation=cpp \
--framework=onnxruntime \
--category=datacenter \
--scenario=Offline \
--execution_mode=test \
--device=cpu  \
--quiet \
--test_query_count=1000 --rerun
```

# References:
- [https://github.com/mkandes/notes/blob/main/2025/06/27.md](https://github.com/mkandes/notes/blob/main/2025/06/27.md)