* [README](https://github.com/hackalog/easydata)
* [Read the Docs](https://cookiecutter-easydata.readthedocs.io/en/latest/?badge=latest)
   * What is EasyData
   * EasyData Opinions (design choices that went into how EasyData was built)
   * Datasets (about the `Datset` object)
   * Example Notebooks
      * Basic Starter Notebook
      * Template notebooks for how to create common Dataset objects
* [Built-in Docs](https://github.com/hackalog/easydata/tree/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata). These are part of the template and are generated as part of an easydata repo under `reference/easydata`
   * [Setting up and Maintaining your Conda Environment (Reproducibly)](https://github.com/hackalog/easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata/conda-environments.md)
   * [Getting and Using Datasets](https://github.com/hackalog/easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata/datasets.md)
   * [Setting up git and Checking Out the Repo](https://github.com/hackalog/easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata/git-configuration.md)
   * [The Easydata Git Workflow](https://github.com/hackalog/easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata/git-workflow.md)
   * [Using Notebooks for Analysis](https://github.com/hackalog/easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata/notebooks.md)
   * [Specifying paths in Easydata](https://github.com/hackalog/easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata/paths.md)
   * [Sharing your Work](https://github.com/hackalog/easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata/sharing-your-work.md)
   * [Troubleshooting Guide](https://github.com/hackalog/easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/reference/easydata/troubleshooting.md)

* [This wiki](https://github.com/hackalog/easydata/wiki)

   * [Basing a repo off a fresh easydata project](https://github.com/hackalog/easydata/wiki/Basing-a-repo-off-a-fresh-easydata-project)
   * [Catalog of EasyData Documentation](https://github.com/hackalog/easydata/wiki/Catalog-of-EasyData-Documentation)
   * [CI for Environments](https://github.com/hackalog/easydata/wiki/CI-for-Environments)
   * [Conda Environment Muckery](https://github.com/hackalog/easydata/wiki/Conda-Environment-Muckery)
   * [Configuring SSH Access to Github](https://github.com/hackalog/easydata/wiki/Configuring-SSH-Access-to-Github)
   * [Configuring SSH Access to Github or GitLab](https://github.com/hackalog/easydata/wiki/Configuring-SSH-Access-to-Github-or-GitLab)
   * [EasyData Talks and Tutorials](https://github.com/hackalog/easydata/wiki/EasyData-Talks-and-Tutorials)
   * [Getting Started with EasyData Environments](https://github.com/hackalog/easydata/wiki/Getting-Started-with-EasyData-Environments)
   * [Git Extreme Actions](https://github.com/hackalog/easydata/wiki/Git-Extreme-Actions)
   * [Git Tutorial](https://github.com/hackalog/easydata/wiki/Git-Tutorial)
   * [GitHub (GitLab) Workflow Cheat Sheet](https://github.com/hackalog/easydata/wiki/GitHub-(GitLab)-Workflow-Cheat-Sheet)
   * [Github Workflow Cheat Sheet](https://github.com/hackalog/easydata/wiki/Github-Workflow-Cheat-Sheet)
   * [Merging Easydata Changes into a Generated Project](https://github.com/hackalog/easydata/wiki/Merging-Easydata-Changes-into-a-Generated-Project)
   * [Reproducibility Bugs](https://github.com/hackalog/easydata/wiki/Reproducibility-Bugs)
   * [Testing changes to Easydata](https://github.com/hackalog/easydata/wiki/Testing-changes-to-Easydata)
   * [Why don't you use X instead?](https://github.com/hackalog/easydata/wiki/Why-don't-you-use-X-instead%3F)

## [[EasyData Talks and Tutorials]]
   * [Zeno Does Data Science- The Paradoxical Quest for Reproducibility - Kjell Wooding | PyData NYC 2022](https://youtu.be/-F7UVIdEl7Y)
   * [Makefiles: One Great Trick for Making Your Conda Environments More Managable | PyData Global 2021](https://www.youtube.com/watch?v=cCzkL9DhWEE)
   * [Love Your (Data Scientist) Neighbour - Amy Wooding | PyData Global 2021](https://youtu.be/KrIRTPvzLHM?t=45)
   * [Up your Bus Number - A Reproducible Data Science Workflow - Kjell Wooding, Amy Wooding | PyData NYC 2018](https://www.youtube.com/watch?v=x7gukmVdAxw)

## Blog Posts
* Hackalog Blog
   * [API Ch-ch-changes](https://hackalog.github.io/api-changes) A quick guide to the changes in EasyData 2 - June 2, 2021
   * [Making a git-friendly Catalog Format](https://hackalog.github.io/git-friendly-catalog) API Lessons learned from a year of building (and using) Easydata - May 25, 2021
   * [Cache is Magic](https://hackalog.github.io/cache-magic) Caching is finicky, but magical when you get it right. - May 6, 2020
   * [Implementing the DatasetGraph](https://hackalog.github.io/dataset-graph) How the Dataset DAG became a hypergraph became the DatasetGraph. - May 4, 2020
   * [Building Transformers and Datasets](https://hackalog.github.io/transformers-and-datasets) The Easydata Dataset dependency hypergraph, described. - April 13, 2020
   * [Building a Dataset Dependency Graph for Easydata](https://hackalog.github.io/dataset-dag) We thought we were building a graph of dependencies. Turns out we had a hypergraph. - March 30, 2020
   * [Reproducible Data Science](https://hackalog.github.io/reproducibility) What's the hardest part about reproducible data science? Recognizing the hard parts. - February 20, 2020
   * [The Self-Documenting Makefile](https://hackalog.github.io/makefile-add-help) How to include a self-documenting `show-help` target in every `Makefile` you create, and make it your default rule. - January 28, 2020
   * [Myths of the Python Environment Managers](https://hackalog.github.io/virtualenvs) - January 20, 2020


## Repos
* [ReproAllTheThings](https://github.com/acwooding/ReproAllTheThings) Showcase for the Easydata framework (and regular test case) created by reproducing the EmbedAllTheThings notebooks by jc-healy.
* [EasyData Tutorial](https://github.com/acwooding/easydata-tutorial) Supporting materials for the 2021 Pydata Global Tutorial "Love your (Data Science) Neighbour"
* [Make Better Defaults](https://github.com/hackalog/make_better_defaults) Improving your data science workflows with "make". A Pydata Global 2021 Talk
* [Up Your Bus Number](https://github.com/hackalog/bus_number) Up Your Bus Number: A Primer for Reproducible Data Science. A Pydata NYC 2018 Tutorial.
