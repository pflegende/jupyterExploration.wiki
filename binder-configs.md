# binder config in gh repo:

## environment.yml

**use environment.yml, your runtime.txt will be ignored** [details](https://mybinder.readthedocs.io/en/latest/using/config_files.html)

## PIPFILE als auch PIPFILE.LOCK

PIPFILE als auch PIPFILE.LOCK

Wenn sowohl PIPFILE als auch PIPFILE.LOCK von REPO2Docker gefunden werden, wird der erstere zugunsten der Sperrdatei ignoriert. Beachten Sie auch, dass diese Dateien Pakete und Entwicklungspakete unterscheiden, und Repo2Docker installiert beide Arten.

## setup.py

setup.py by running pip ....


## [<<<< may be something for julia and R <<<<<](https://mybinder.readthedocs.io/en/latest/using/config_files.html)


## requirements.txt

requirements.txt a list of Python packages 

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


## runtime.txt

???


