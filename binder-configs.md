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

only the package name (not: "apt install" or something this)
base image used is usually the latest released version of Ubuntu

## postBuild

first line is #!/bin/bash

## runtime.txt

???


