## Binder dont want nextcloud


apt.txt
```
tmux
nextcloud
snap
```

nextcloud wird als nicht vorhd. :

`Unable to locate package nextcloud`


```
Step 38/48 : RUN apt-get -qq update && apt-get install --yes --no-install-recommends nextcloud snap tmux && apt-get -qq purge && apt-get -qq clean && rm -rf /var/lib/apt/lists/*
 ---> Running in b3bb53eb16c6
Reading package lists...
Building dependency tree...
**Reading state information...**
**E: Unable to locate package nextcloud**
Removing intermediate container b3bb53eb16c6
The command '/bin/sh -c apt-get -qq update && apt-get install --yes --no-install-recommends nextcloud snap tmux && apt-get -qq purge && apt-get -qq clean && rm -rf /var/lib/apt/lists/*' returned a non-zero code: 100
```


### complete binder log:

```
Waiting for build to start...
Picked Git content provider.
Cloning into '/tmp/repo2dockermjtor6nj'...
HEAD is now at 9672562 rclone del.
Building conda environment for python=3.7Using PythonBuildPack builder
Building conda environment for python=3.7Building conda environment for python=3.7Step 1/48 : FROM buildpack-deps:bionic
 ---> 72ccd8e28f8d
Step 2/48 : ENV DEBIAN_FRONTEND=noninteractive
 ---> Using cache
 ---> 851488517ff1
Step 3/48 : RUN apt-get -qq update &&     apt-get -qq install --yes --no-install-recommends locales > /dev/null &&     apt-get -qq purge &&     apt-get -qq clean &&     rm -rf /var/lib/apt/lists/*
 ---> Using cache
 ---> 1ccfce94dcd1
Step 4/48 : RUN echo "en_US.UTF-8 UTF-8" > /etc/locale.gen &&     locale-gen
 ---> Using cache
 ---> e46609cc845a
Step 5/48 : ENV LC_ALL en_US.UTF-8
 ---> Using cache
 ---> ddfd7444f3a2
Step 6/48 : ENV LANG en_US.UTF-8
 ---> Using cache
 ---> 21c58dbb1fd6
Step 7/48 : ENV LANGUAGE en_US.UTF-8
 ---> Using cache
 ---> 8d164271f61b
Step 8/48 : ENV SHELL /bin/bash
 ---> Using cache
 ---> 717bad870cc5
Step 9/48 : ARG NB_USER
 ---> Using cache
 ---> f884aeffd356
Step 10/48 : ARG NB_UID
 ---> Using cache
 ---> 9a82a456250f
Step 11/48 : ENV USER ${NB_USER}
 ---> Using cache
 ---> 33d3b5049d94
Step 12/48 : ENV HOME /home/${NB_USER}
 ---> Using cache
 ---> c7d6d45756ad
Step 13/48 : RUN groupadd         --gid ${NB_UID}         ${NB_USER} &&     useradd         --comment "Default user"--create-home         --gid ${NB_UID}         --no-log-init         --shell /bin/bash         --uid ${NB_UID}         ${NB_USER}
 ---> Using cache
 ---> 7b05f3b7e1c1
Step 14/48 : RUN wget --quiet -O - https://deb.nodesource.com/gpgkey/nodesource.gpg.key |  apt-key add - &&     DISTRO="bionic" &&     echo "deb https://deb.nodesource.com/node_14.x $DISTRO main" >> /etc/apt/sources.list.d/nodesource.list &&     echo "deb-src https://deb.nodesource.com/node_14.x $DISTRO main" >> /etc/apt/sources.list.d/nodesource.list
 ---> Using cache
 ---> fa68171a49b7
Step 15/48 : RUN apt-get -qq update &&     apt-get -qq install --yes --no-install-recommends        less        nodejs unzip        > /dev/null &&     apt-get -qq purge &&     apt-get -qq clean &&     rm -rf /var/lib/apt/lists/*
 ---> Using cache
 ---> 773a1e1c9370
Step 16/48 : EXPOSE 8888
 ---> Using cache
 ---> 9f46866b8614
Step 17/48 : ENV APP_BASE /srv
 ---> Using cache
 ---> c04450dceafb
Step 18/48 : ENV NPM_DIR ${APP_BASE}/npm
 ---> Using cache
 ---> 79a74ad99db2
Step 19/48 : ENV NPM_CONFIG_GLOBALCONFIG ${NPM_DIR}/npmrc
 ---> Using cache
 ---> 388ef6998eb3
Step 20/48 : ENV CONDA_DIR ${APP_BASE}/conda
 ---> Using cache
 ---> 8e27273ef50d
Step 21/48 : ENV NB_PYTHON_PREFIX ${CONDA_DIR}/envs/notebook
 ---> Using cache
 ---> 50e109f797f2
Step 22/48 : ENV KERNEL_PYTHON_PREFIX ${NB_PYTHON_PREFIX}
 ---> Using cache
 ---> 715905f9f45b
Step 23/48 : ENV PATH ${NB_PYTHON_PREFIX}/bin:${CONDA_DIR}/bin:${NPM_DIR}/bin:${PATH}
 ---> Using cache
 ---> 5aa6bcd326d1
Step 24/48 : COPY --chown=1000:1000 build_script_files/-2fusr-2flib-2fpython3-2e8-2fsite-2dpackages-2frepo2docker-2fbuildpacks-2fconda-2factivate-2dconda-2esh-391af5 /etc/profile.d/activate-conda.sh
 ---> Using cache
 ---> 0228fc7e7200
Step 25/48 : COPY --chown=1000:1000 build_script_files/-2fusr-2flib-2fpython3-2e8-2fsite-2dpackages-2frepo2docker-2fbuildpacks-2fconda-2fenvironment-2epy-2d3-2e7-2efrozen-2eyml-037262 /tmp/environment.yml
 ---> Using cache
 ---> 24a79c23efce
Step 26/48 : COPY --chown=1000:1000 build_script_files/-2fusr-2flib-2fpython3-2e8-2fsite-2dpackages-2frepo2docker-2fbuildpacks-2fconda-2finstall-2dminiforge-2ebash-514214 /tmp/install-miniforge.bash
 ---> Using cache
 ---> 4065a6144f3e
Step 27/48 : RUN mkdir -p ${NPM_DIR} && chown -R ${NB_USER}:${NB_USER} ${NPM_DIR}
 ---> Using cache
 ---> 5316210e16cb
Step 28/48 : USER ${NB_USER}
 ---> Using cache
 ---> 2b8d289a605b
Step 29/48 : RUN npm config --global set prefix ${NPM_DIR}
 ---> Using cache
 ---> b356b15ba43a
Step 30/48 : USER root
 ---> Using cache
 ---> fd098706749e
Step 31/48 : RUN TIMEFORMAT='time: %3R' bash -c 'time /tmp/install-miniforge.bash' && rm /tmp/install-miniforge.bash /tmp/environment.yml
 ---> Using cache
 ---> 73924a7be696
Step 32/48 : ARG REPO_DIR=${HOME}
 ---> Using cache
 ---> d67619704d80
Step 33/48 : ENV REPO_DIR ${REPO_DIR}
 ---> Using cache
 ---> 30bfd0fef56a
Step 34/48 : WORKDIR ${REPO_DIR}
 ---> Using cache
 ---> 390c4685c3a6
Step 35/48 : RUN chown ${NB_USER}:${NB_USER} ${REPO_DIR}
 ---> Using cache
 ---> 8562cb2e4a60
Step 36/48 : ENV PATH ${HOME}/.local/bin:${REPO_DIR}/.local/bin:${PATH}
 ---> Using cache
 ---> 3219a5e62ec6
Step 37/48 : ENV CONDA_DEFAULT_ENV ${KERNEL_PYTHON_PREFIX}
 ---> Using cache
 ---> 59c95dab5a51
Step 38/48 : RUN apt-get -qq update && apt-get install --yes --no-install-recommends nextcloud snap tmux && apt-get -qq purge && apt-get -qq clean && rm -rf /var/lib/apt/lists/*
 ---> Running in b3bb53eb16c6
Reading package lists...
Building dependency tree...
**Reading state information...**
**E: Unable to locate package nextcloud**
Removing intermediate container b3bb53eb16c6
The command '/bin/sh -c apt-get -qq update && apt-get install --yes --no-install-recommends nextcloud snap tmux && apt-get -qq purge && apt-get -qq clean && rm -rf /var/lib/apt/lists/*' returned a non-zero code: 100
```