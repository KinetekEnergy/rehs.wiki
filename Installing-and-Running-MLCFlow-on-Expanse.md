# Create a JupyterLab Session

## Galyleo

We will launch a JupyterLab on Expanse with [galyleo](https://github.com/mkandes/galyleo).

Put the location of galyleo in the path environment variable. You can add it do your .bashrc so it's always present.

```bash
export PATH="/cm/shared/apps/sdsc/galyleo:${PATH}"
```

### Conda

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
```

Save it as `mlcflow-dev.yaml`. 

Make sure to put this in your home directory. You can check where your home directory is by doing `echo $HOME` and then switching to that directory (hint: type `pwd` to see where you are currently at).

Run the following command to create the JupyterLab environment:

```bash
galyleo launch --account <your account> --partition gpu-debug --cpus 10 --memory 92 --gpus 1 --time-limit 00:30:00 --conda-yml mlcflow-dev.yaml
```

Make sure to replace `<your account>` with your actual account username.

Open the URL it gives you in your browser.

### Tips

- Use JupyterLab's terminal app to run commands within your conda environment (ex: `pip install mlcflow`).
- You can install more things in conda if needed
- If you need to start from scratch, you can close the JupyterLab session and change the YAML file. Then, start a new session and it will rebuild the environment.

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

# Set up MLCFlow

