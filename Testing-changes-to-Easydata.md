It's a bit of a rat's nest right now...but tests exist. 

### Testing basic cookie cutter functionality
There are tests that we inherited from cookiecutter-datascience.

`pytest` in `tests` will run it

Currently fails one of the tests because our directory structure is different. This needs to get fixed. 

### Testing everything else

#### Build an easydata project
In ci this is scripted via `.circleci/config.yml`. Let's walk through the manual, local checks.

Run `cookiecutter repo-location` with the repo on the branch to be tested, input `test-env` as the project and repo name.

#### Create the environment

    cd test-env
    make create_environment
    conda activate test-env
    #touch environment.yml
    make update_environment

#### Run tests

    python src/tests/make_test_datasets.py
    make test

#### Test documentation notebooks

    cd docs
    purest -v test_docs.py

#### Check other make commands

    conda deactivate
    make delete_environment

