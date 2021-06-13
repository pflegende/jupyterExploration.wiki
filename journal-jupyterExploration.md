### R 

forked from
https://github.com/binder-examples/r

mostly relevant:

"one more thing" for ipynb 
the file:
`install.R`
```
install.packages("tidyverse")
install.packages("rmarkdown")
install.packages("httr")
install.packages("shinydashboard")
install.packages('leaflet')
```

add from 
https://github.com/CharlotteJana/pdmpsim
the prelimarations for `pdmpsim` :

```
# install.packages("devtools")
devtools::install_github("CharlotteJana/pdmpsim")
```
to this file:
`install.R`


---

### some tool for syncing jupyter2gh

https://github.com/jckantor/nbpages


***
***

here more "tecnicExploarion" specific things like this 

pflegende/BetteninventurTH/commit/6f5aaa208106c030f3b64945a215fcfb006488cf#commitcomment-40822911 to find in the jupyterExploration Wiki 

"...
22 Juli 2020 19:30
Datei v. 21.
-> hub.gke.mybinder.org/user/jupyterlab-jupyterlab-demo-9wz1lqfp/lab
-> complete Run (== dl Morgenpost)
-> dl u4
-> upl gh.BetteninventurTH
(ergo zu dem Zeitpkt ok im JupyterLab)

22 Juli 2020 14:54
the o.g. binder link is again outdated
not a "persistent" on JupyterHub hosted docker-repo (dfile or image?)

a other open question is +1 what are the credetntials you must give in the myBinder Docker-Generator for

a) getting a longLiving ipynb link

b) getting a ipynb link also for non-gh residing jupyterbooks-files
..."