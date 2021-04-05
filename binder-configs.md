# binder config in gh repo:


## dockerfile

**If a Dockerfile is present, all other configuration files will be ignored.**

look at:
https://mybinder.readthedocs.io/en/latest/tutorials/dockerfile.html

also:
https://repo2docker.readthedocs.io/en/latest/config_files.html

also:
e.g. https://github.com/binder-examples/jupyter-stacks-datascience

also:
https://github.com/binder-examples/minimal-dockerfile

```
FROM python:3.7-slim
# install the notebook package
RUN pip install --no-cache --upgrade pip && \
    pip install --no-cache notebook

# create user with a home directory
ARG NB_USER
ARG NB_UID
ENV USER ${NB_USER}
ENV HOME /home/${NB_USER}

RUN adduser --disabled-password \
    --gecos "Default user" \
    --uid ${NB_UID} \
    ${NB_USER}
WORKDIR ${HOME}
USER ${USER}
```
From this point, you can start adding files, installing packages, etc.


## environment.yml

**use environment.yml, your runtime.txt will be ignored** [details](https://mybinder.readthedocs.io/en/latest/using/config_files.html)

https://github.com/jupyterhub/repo2docker

### conda environment.yml
https://github.com/binder-examples/conda/blob/master/environment.yml

```
name: example-environment
channels:
  - conda-forge
dependencies:
  - numpy
  - psutil
  - toolz
  - matplotlib
  - dill
  - pandas
  - partd
  - bokeh
  - dask

```
© 2021 GitHub, Inc.

### conda-pip
https://github.com/binder-examples/python-conda_pip/blob/master/environment.yml

If you use environment.yml, then Binder will use a Miniconda distribution to install your packages. However, you may still want to use pip. **In this case, you should not use a requirements.txt file, but instead use a - pip section in environment.yml.** This repository is an example of how to construct your environment.yml file to accomplish this.

```
name: example-environment
channels:
  - conda-forge
dependencies:
  - python
  - numpy
  - pip
  - pip:
    - nbgitpuller
    - sphinx-gallery
    - pandas
    - matplotlib
```


## PIPFILE als auch PIPFILE.LOCK

PIPFILE als auch PIPFILE.LOCK

Wenn sowohl PIPFILE als auch PIPFILE.LOCK von REPO2Docker gefunden werden, wird der erstere zugunsten der Sperrdatei ignoriert. Beachten Sie auch, dass diese Dateien Pakete und Entwicklungspakete unterscheiden, und Repo2Docker installiert beide Arten.

???  ???

## setup.py

setup.py by running pip ....
??? https://github.com/jupyterhub/repo2docker/blob/master/repo2docker/buildpacks/pipfile/__init__.py ???

## [<<<< may be something special for julia and R <<<<<](https://mybinder.readthedocs.io/en/latest/using/config_files.html)


## requirements.txt

requirements.txt defines a list of Python packages 

### e.g. jupyter-extension

https://github.com/binder-examples/jupyter-extension :
```
numpy
matplotlib
ipywidgets
jupyter_contrib_nbextensions
```
this needs  a postBuild file to enable it: see -> `postBuild (ext)`

### getting data
https://github.com/binder-examples/getting-data

```
matplotlib
scikit-image
https://github.com/betatim/rio-tiler/archive/0cbe4ecbc638ec6d7136ab1ffa50f2b9fb48bbd8.zip
rasterio
```

## apt.txt

add only the package name (not: "apt install" or something this)
base image used is usually the latest released version of Ubuntu

e.g.

file apt.txt:
```
tmux
```


## postBuild

first line is #!/bin/bash

You should include set -e or the equivalent at the start of the script to avoid errors being silently ignored.

An example use-case of postBuild file is JupyterLab’s demo on mybinder.org. It uses a postBuild file in a folder called binder to prepare their demo for binder. -> https://github.com/jupyterlab/jupyterlab-demo/blob/master/binder/postBuild


`postBuild (ext)`
-> ->
```
jupyter contrib nbextension install --user
jupyter nbextension enable --py widgetsnbextension
jupyter labextension install @jupyter-widgets/jupyterlab-manager@0.38 --minimize=False
```


## start 

Run code before the user sessions starts

A script that can contain simple commands to be run at runtime (as an ENTRYPOINT to the docker container). If you want this to be a shell script, make sure the first line is #!/bin/bash. The last line must be exec "$@" or equivalent.

Use this to set environment variables that software installed in your container expects to be set. This script is executed each time your binder is started and should at most take a few seconds to run.

If you only need to run things once during the build phase use postBuild - Run code after installing the environment.

## runtime.txt

[???? work in progress ????](https://mybinder.readthedocs.io/en/latest/using/config_files.html)



