## Conda

You will first need to install conda in your environment. Check the conda docs and install *miniconda.*

Create your conda environment. You can use a YAML configuration file if it is provided. Install baseline tools like `pip` or `python` or anything else which you will use.

## MLCFlow

Install the MLCFlow library by going [here](https://docs.mlcommons.org/mlcflow/install/).

Note: the installation documentation might ask you to install some dependencies with `apt` or `apt-get`. However, you most likely won't have superuser (sudo) privileges). Instead, use conda to install those packages.

Note: the documentation might ask you to create a venv. Do not do this. A venv is python's version of a virtual environment, which is unnecessary because we are already using a conda environment.