Here are some common tasks in git/github. See also [Configuring SSH Access to Github] and the [Git Tutorial].

This cheat sheet assumes you call your primary branch **master**. As of October 1, 2020, you'll want to get in the habit of typing **main** everywhere you see **master** below, as it will be the new github default.

[Configuring SSH Access to Github]: https://github.com/hackalog/cookiecutter-easydata/wiki/Configuring-SSH-Access-to-Github
[Git Tutorial]: https://github.com/hackalog/cookiecutter-easydata/wiki/Git-Tutorial


Wondering how to use git/GitHub effectively with easydata?

Here's our suggestion for a reliable git workflow.
## Create a standard setup
### Walk softly, and carry a personal Fork
First, we strongly recommend work from your own fork. Instructions for doing this are included in the [README](https://github.com/hackalog/cookiecutter-easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/README.md) that shipped with your easydata-based repo.

### Swimming Upstream
Next, you should configure your git remotes so that `origin` refers to your personal github fork, and `upstream` refers to the source repo. Again, the [README](https://github.com/hackalog/cookiecutter-easydata/blob/master/%7B%7B%20cookiecutter.repo_name%20%7D%7D/README.md) tells you how. 

### Can't see the forest for the branches
To make life easiest, use your `master` branch **only** for tracking changes in the upstream repo, and do all your development work **in branches**. This combination makes it much easier not only to stay up to date with changes the project repo, but also makes it easier to submit Pull Requests (PRs) against the upstream project repo should you want to contribute.

## Our reliable git workflow

We suggest you start each day by doing this:

### Where was I? What was I doing? Did I check it in?
```bash
git branch
git status
git add -p   # accept or reject parts of the patch
git commit -m "your commit message here"
```

### Did I do any work elsewhere?
Did you do work on your branch, but on a different machine? Make sure your local branch is up-to-date with your fork:
```bash
git checkout master
git fetch origin --prune
git merge origin/master
```

### What happened upstream?
Next, check if the upstream repo has been updated:

```bash
git checkout master
git fetch upstream --prune
git merge upstream/master
git push origin master
make update_environment
```

### Update your local branches
Now that your master is up-to-date, you should use it to update your working branches. If you are already developing in a branch called, e.g. `my_branch`, do this before writing any more code:

```bash
git checkout my_branch
git merge master
git push origin my_branch
```

Create a clean working branch by doing a:
```bash
git checkout master
git checkout -b new_branch_name
```

### Clean up, clean up, everybody, everywhere
Finally, clean up any of your old branches that are fully merged.
```bash
git branch --merged master
git branch -d {name_of_merged_branch}
```

This should be enough to get you going!