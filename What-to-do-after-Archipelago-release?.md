After we submit our development branch (`sc2-next`) to upstream and Archipelago releases, the following tasks need to be made:

This guide assumes the following git remotes configured:  
Generator:  
origin: leads to https://github.com/ArchipelagoMW/Archipelago  
sc2: leads to https://github.com/archipelago-sc2/Archipelago  

Data:  
sc2: leads to https://github.com/archipelago-sc2/Archipelago-SC2-data  

## 1. Generator: Archive the old sc2-next branch:  
As the upstream squashes commits in the PRs and `sc2-next` has a lot of them, we want to archive our history (for git blame usage)
```bash
git checkout sc2-next
git checkout -b sc2-next-AP_VERSION
```
Replace the AP_VERSION with the Archipelago version that was released.  
This archive can be used for example for git blame (getting why was something done in a way)

## 2. Generator: Create a new `sc2-next` branch:  
We want to generate a fresh `sc2-next` branch from upstream `main` branch.  
This overwrites the `sc2-next` branch but we've archived it in the previous step in order to not lose any data nor metadata.  
First disable the push rule in the administration:
https://github.com/archipelago-sc2/Archipelago/settings/rules
```bash
git checkout main
git pull origin main
git branch -D sc2-next
git checkout -b sc2-next
git push sc2 --force
```
Then re-enable the rule again

## 3. Data: Update CI/CD targets
On branch `sc2-next` (before merging to `master`):  
Open file `.github/workflows/build.yml` and check the used API level for `master` branch in the `Deploy` step.  
Do this before pushing the update to `master`, so the old API release for previous client won't get overwritten with a new stuff!

## 4. Data: Update the `master` branch for data:  
```bash
git pull sc2
git checkout master
git merge sc2-next
git push sc2
```

## 5. Data: Ensure that `sc2-next` has everything from `master`:  
```bash
git checkout sc2-next
git merge master
git push sc2
```
In order to do that, you might need to temporarily disable the rules in: https://github.com/archipelago-sc2/Archipelago-SC2-data/settings/rules