I get asked a lot of git questions. Here's where I keep the more extreme answers

## Nuke Master From Orbit
Okay, I now know my `master` branch was supposed to be used only to track the upstream project. How do I reset it to be in sync with upstream?

Here we assume you already have configured your `upstream` remote correctly.
```
git remote update
# the double hyphen ensures that upstream/master is
# considered as a revision and not confused as a path
git reset --hard upstream/master --
```

Then push this new branch-head to your origin repository, ignoring the fact that it won't be a fast-forward:
```
git push origin +master
```
ref: https://stackoverflow.com/questions/8134960/how-to-revert-master-branch-to-upstream
