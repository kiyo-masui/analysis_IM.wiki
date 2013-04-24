# Setting up and getting started

# Quick Start Guide

### Dependencies
Make sure you have all the dependencies listed below.  On the CITA machine chime, you can resolve all dependencies by pointing to my python libraries.  Type (for a bash shell, in csh 'export XXX=stuff' -> 'setenv XXX stuff'):

```bash
module load gcc python
export PYTHONPATH=":/cita/h/home-3/kiyo/programs/python/lib:/cita/h/home-3/kiyo/programs/python/lib/python2.6/site-packages:$PYTHONPATH"
```

Add these lines to your .bachrc or .tcshrc.

This code depends on the Kiyo's
personal utilities package: kiyopy (available from github, user: kiyo-masui) as
well as several external packages: scipy, numpy, ephem, pyfits.  Also, parts of the code require python > 2.6 and numpy > 1.3/scipy 0.7 (however there are features in the numpy 1.5/scipy 0.8 that I would eventually like to exploit, so if you have the option, download these).

### Getting the code
Now check out the code.  Note that these instructions can be adapted to get the kiyopy library if you are not pointing to my installation; check out the library and add it to your PYTHONPATH.  If you want to eventually have write privileges to the code repository you will need a github account with an ssh key set up.  I provide two sets of instructions, the first if you have a git hub account working (recommended), the second if you don't.  It isn't hard to change a repository without write permissions to one that does after the fact.

If you a github account set up:

```bash
# Check that you have access to github
ssh git@github.com
# Check out a copy of the code
git clone git@github.com:kiyo-masui/analysis_IM.git
```

If you want repository write permissions, you need to contact kiyo with your git user name.

If you do not have a git hub accout:

```bash
git clone git://github.com/kiyo-masui/analysis_IM.git
```

### Making your branch (Don't skip this step)

You should make a git branch of the code for you to work on.  That way you will have full control over the code in that branch, not having to worry about changes other people introduce in the master branch.  Also, you can change the code without worrying about messing other people up.  This only takes a moment, so please just do it.

First choose a branch name.  Here we will use `branch_name`.  Then run:

```bash
cd analysis_IM
# If you've already been working in the master branch, you will need to commit any changes.  
# This is safe as long as you never push to master
git commit -a -m "message"
# Make the branch
git branch branch_name
# Switch to the new branch
git checkout branch_name
# Put the new branch into the github repository
git push origin branch_name
```

You can make as many branches as you'd like.  

### Typical workflow

In your branch, edit files and test the code. When you have made a set of changes that you like, you can commit those to your local copy. Steps: 1) get your local copy up to date with the your github branch, 2) inspect the changes you made, 3) commit your changes:

```bash
# pull in any changes that someone else may have made to your branch since you last committed
git pull origin branch_name
# where branch_name is the name of your branch
# check to see which files you edited, and which are untracked by git
git status
# optionally review the changes that you made in this revision
git difftool
# indicate the files that you'd like to commit
git add file1.py file2.dat file3.py
# then commit them to your local copy (this does not touch anything publicly available on github yet
git commit 
```

Once you have a set of commits that you are happy with, and would like to present on your branch on the github site, 
```bash
git push origin your_branch_name
```

Other people will be making changes to their branches, and you can (and should) stay up to date so that the branches do not depart too widely. You want to merge their branch with yours.

```bash
# Show all the current branches
git branch
# Get someone else's branch for the first time.
git fetch
git checkout -t origin/their_branch_name
# check out their branch as your local copy 
git checkout their_branch_name
# now bring your local copy of their branch up to date with what's on github
git pull origin their_branch_name
# now go back to your branch
git checkout my_branch_name
# and merge their most recent branch into yours 
git merge their_branch_name
# there may be conflicts marked by >>>>> and <<<<<; deal with differences in blocks
# commit the newly-merged version of your branch
git commit -a -m "message"
# it is probably a good idea to push a working, merged version 
git push origin your_branch_name
```

Users may have some number of branches for independent development, but there is one special branch called "master" which is "the real code". In addition to individual developer's branches, you can stay up to date with the main version through

```bash
# Keep your local version of the main branch in sync (do this often)
git checkout master # then
git pull origin master
# Merge changes in master into your own branch (do this often)
git checkout branch_name # then
git merge master
```

At any point, you can push your branch to github using

```bash
# Synchronize your branch in the main repository, with your local version
git checkout branch_name
git push origin branch_name
```

Note that for git pull (push) you are pulling to (pushing from) the locally checked out branch, and that `origin master` and `origin branch_name` refers to that branch at the git hub repository.

**Only authorized people (Kiyo) are allowed to merge a working branch into the main (master) branch.**  This is to reduce the number of catastrophic bugs that make their way into the production branch.  There are no permissions set, I'm just relying on everyone playing nice.  To be explicit, **do not**:

```bash
# Pushing any code into the main branch at git hub
git push origin master 
# merging your branch into master locally, not forbidden, but not recommended.
git checkout master # then
git merge branch_name
```

### Environment Variables (optional)

Environment variable are used in the input files so that the same input file
can be used on different systems (and by different users) without changing the
input file (pain in the ass if this input file is versioned!).  Currently I am
using several environment variables which any user should set in their .bashrc or
.tcshrc.

* $RAID_PRO - raid-project/gmrt/ at CITA.  The mount point is unfortunately machine dependent (either /mnt/raid-project/gmrt/ or /cita/d/raid-project/gmrt/
* $GBT_DATA - Points to raw GBT data. Must be readable but doesn't have to be
writable.  On the CITA chime machine this can be found in $RAID_PRO"kiyo/data/guppi_data/"
* $GBT_OUT - Points to the directory where outputs and intermediate files are
stored.  The programs will build subdirectories in this one.  Must be writable.
* $GBT_KM - Kiyo's $GBT_OUT.  Has lots of data products and such in it.  Currently this is RAID_PRO"kiyo/gbt_out/"

In addition your $PYTHONPATH variable MUST
begin with a ':'.  The ':' is like adding a blank string
to your python path and tells the interpreter that the current working
directory is to be added to the path.

### Compile map making code (optional)

You will need to do this if you plan to ever make maps.

The _cholesky module (part of the clean map maker) can only be compiled (or run) on CITA host prawn, which uses special libraries and GPUs to accelerate solving for the clean map. However this is only used for the larger map making operations so unless you need it don't worry about it too much for the short term.

To compile the code you will need cython to be installed. It is included in the python module (the `module load python` above) on most CITA machines. 

```bash
# You only need the following line to compile the _cholesky module on prawn.
module load acmp-gpu # Put this in the prawn section of your bashrc.

cd analysis_IM/map
python setup.py build_ext --inplace
# On machines other than prawn, compiling the _cholesky module will fail.  This is fine.
```

### Making sure it all works

To make sure it all works, try some of the unit tests. These tests check that the code is working without actually doing any analysis or generating any output.

```bash
cd analysis_IM/python_km
python core/test_data_block.py
python core/test_algebra.py
python core/test_fitsGBT.py
python pipeline/test_manager.py # currently broken... fixme.
```

To actually run some of the data through a (simplified) pipeline, try running the tutorial pipeline. Make sure you have the above environment variables set and have the map code compiled.

```bash
python pipeline/manager.py input/tutorial.py
```


### Internal Dependencies

Note that for the paths to the different packages in the subdirectories to work
out, the python interpreter should be invoked from the python_km directory. i.e.:

```bash
python core/test_data_block.py
```

not :

```bash
cd core
python test_data_block.py
```

This will make a difference for code that depends on code in a different
directory.  The other option (if you prefer it... I don't) is to add the analysis_IM directory to your $PYTHONPATH.

### Common Problems

Here are some trivial things that people often seem to get stuck on:

Environment variables not being set: two common reasons your .bashrc isn't being run at login.  Firstly you may be using cshell instead of bash (`echo $SHELL` will tell you your shell).  New users at CITA seem to be given cshell or bash randomly with equal probability email requests@cita.utoronto.ca to fix this.  Secondly, on remote login, .profile and .bash_profile are run with priority over .bashrc.  If you have one of these files, add the following line to them: 

```bash
. .bashrc
```


# Navigation
[[Pipeline Primer]] Contents

[[Time Stream Data Format]]

[[Map Data Format]]

[[Pipeline and Stages]]

[[Setting Up and Getting Started]]