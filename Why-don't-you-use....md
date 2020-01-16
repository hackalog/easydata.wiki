This page collects tools that have been suggested for inclusion in easydata

## Virtual Environments
### Pipenv
We tried. We really did. In the end, while it had some nice features (notably `pipenv shell` for use in Makefiles), it made some decisions which made it less useful for our application. In particular, there's no way to specify the version of python required. This is pretty much a fatal flaw for our use cases.

### Poetry
We like the .toml format. We may give it a try soon.


## DAG Managers
### DVC
DAG Version Control. Essentially a git-for-datasets, plus the plumbing to create DAGS for data refinement or model generation. We are looking at this one.
