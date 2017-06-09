# Testing data

Example JSON/JSON5 files for testing can be found in directory `evalData`.

## Insertion of all example files

In directory `evalData` there exists file `testdata_insertion.py`. It enables to put all example files into mongodb and elasticsearch.

First the docker container has to be started to iniatialize mongodb, elasticsearch and flask. Afterwards the directory has to be changed via commandline `$cd evalData` and `testdata_insertion.py` has to be executed via commandline `$python3 testdata_insertion.py`.