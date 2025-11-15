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

## Other repositories
### Item docs
The item docs live in a different repository. Currently it lives in https://github.com/archipelago-sc2/content-docs, and used to live in https://github.com/MatthewMarinets/ap_sc2_icons. The page is [here](https://archipelago-sc2.github.io/content-docs/).

The readme on the repository explains how to set up a workspace.json file. The scripts work by:
* Parsing the Archipelago client repository to extract item, item group, and mission group information
* Parsing the Archipelago mod repository to link items to unlock functions to upgrades, units, and abilities, and finally to icon filepaths
* Checking a local directory containing .dds files extracted from the game files via cascview (or another casc extractor) to convert icon filepaths to actual icons
* Using magick/convert to convert the icons from .dds format to .png
* Using Python scripts to generate HTML pages containing all the icons and parsed information

To update the live version of the page,
* Ensure that the client and mod repos listed in workspace.json are checked out to the live version of the client/mod
* Update the target paths in run_all.py to the live versions of the page. These should be the defaults, so just commenting out all the re-assignments to `paths.<member>` after it's created should work.
* Run the scripts to generate new pages at the live locations
* Uncomment the lines in run_all.py to point the targets back at the beta locations
* Push to archipelago-sc2/content_docs. The pages should automatically after a few moments