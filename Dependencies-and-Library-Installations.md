# Conda

You will first need to install conda in your environment. 

Do `wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh` to download the installation script. This should work for most use cases. In the event that it doesn't work, check the conda docs and install *miniconda* or *miniforge*.

Create your conda environment. You can use a YAML configuration file if it is provided. Install baseline tools like `pip` or `python` or anything else which you will use.

## Managing Conda Environments

Check ![this article](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) to learn more.

# MLCFlow

Install the MLCFlow library by going [here](https://docs.mlcommons.org/mlcflow/install/).

Note: the installation documentation might ask you to install some dependencies with `apt` or `apt-get`. However, you most likely won't have superuser (sudo) privileges. Instead, use conda to install those packages.

Note: the documentation might ask you to create a venv. Do not do this. A venv is python's version of a virtual environment, which is unnecessary because we are already using a conda environment.

# Benchmark Variants

## Onnx

Install Onnx [here](https://pypi.org/project/onnxruntime/) using `pip`.