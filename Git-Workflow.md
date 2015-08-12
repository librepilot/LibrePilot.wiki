Getting set up
---------------
* To get started sign up for an account on [Bitbucket](https://bitbucket.org/account/signup/)
* [Fork the main repository](https://bitbucket.org/librepilot/librepilot/fork)
* Now you can clone your fork using the https or ssh protocol (see TODO:). e.g. `git clone git@bitbucket.org:YOUR_BB_USERNAME/librepilot.git`
* Next add the main LibrePilot remote `git remote add upstream https://bitbucket.org/librepilot/librepilot.git`, you can use anything that makes sense instead of `upstream`, I simply use `bb` to keep the length down.

Optional
* You shouldn't need a `next` branch in your fork so `git branch --set-upstream-to=upstream/next next` `git push origin --delete next`

Starting some work
------------------
* Get the latest from upstream `git fetch upstream`
* Now start you branch e.g., `git checkout -b LP-XX_branch_name upstream/next`
* Make some changes and `git add files`, double check what you are committing `git diff --cached`
* Now commit `git commit`
* . . . Probably some more commits
* Once you have finished working on the branch, push it to your fork `git push --set-upstream origin LP-XX_branch_name`
* Now you can create a pull request at [the main repository](https://bitbucket.org/librepilot/librepilot)

Reviewing someone's work
-----------------------
* To quickly checkout out someone's work do `git fetch https://bitbucket.org/THEIR_USERNAME/librepilot.git <branch_name> && git checkout FETCH_HEAD`
* If you are likely to be reviewing this users work a lot you can add their fork as a remote to save using the full URL each time e.g., `git remote add <dev's_name> https://bitbucket.org/THEIR_USERNAME/librepilot.git` and then each time just do `git fetch <dev's_name> && git checkout <dev's_name>/<branch_name>`