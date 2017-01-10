Welcome to the kennethware-2.0 wiki!

To absorb changes from the upstream provider:

Clone this repository.

    git clone git@github.com:Region13/kennethware-2.0.git

Make sure it has the upstream provider registered.

    git remote -v
    origin	git@github.com:Region13/kennethware-2.0.git (fetch)
    origin	git@github.com:Region13/kennethware-2.0.git (push)
    upstream	git@github.com:CIDI/kennethware-2.0.git (fetch)
    upstream	git@github.com:CIDI/kennethware-2.0.git (push)

If you don't have an 'upstream' remote listed, add it.

    git remote add upstream git@github.com:CIDI/kennethware-2.0.git

Then sync with the upstream project.

   git fetch upstream
   git merge upstream/master
   git push origin/master

See https://help.github.com/articles/syncing-a-fork/