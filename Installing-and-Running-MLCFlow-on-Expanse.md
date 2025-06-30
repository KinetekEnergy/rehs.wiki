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
```