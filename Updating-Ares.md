# Overview

In order to update Ares, we need to pull the changes down from the official `upstream` repositories into our forked repositories.  Later, when the upgrade is kicked off from the web portal, Ares will pull down the new code from our forked repositories on Github to the host machine, and we will need to restart the server.

## Difference Between Normal Upgrade and Fork Upgrade

The only thing that differs from a normal upgrade is that in a non-forked upgrade, Ares can expect there to **not be any** conflicts between the code in the host's local repository and the upgraded code being merged into it (aka merge conflicts).  This allows it to run the git commands without worrying about getting stopped, pull down changes directly from the upstream repositories, and therefore allow it to be done automatically.  In a forked upgrade, we update the fork on our local machines (for safety), test it locally, then push up the changes to the fork on Github.  Then, when the upgrade is run, it will pull those changes from Github down onto the host machine.  You can think of a fork as simply adding an extra buffer or link in the chain.

_Regular code upgrade path_

`Github aresmush repo -> host machine aresmush repo`

_Fork code upgrade path_

`Github aresmush repo -> local (my) machine aresmush repo --push-to--> Github lacunae-fork aresmush repo --kick-off-upgrade--> host machine lacunae-fork aresmush repo` 

----

# Introduction to Updating Forks

When updating a fork, git will bring down the new code locally and attempt to merge the changes into our repositories.  If we have changes that don't exist upstream, git will try to merge the changes automatically, but sometimes, it doesn't have enough information to do that safely, and this is when a merge conflict occurs.  We will have to resolve these merge conflicts ourselves, manually, by choosing what we want from the conflicting code.

This can be done with a simple text editor, but is much easier to do with specialized software that shows the changes from upstream on one side, the state of our code on the other, and the resulting merged code in the center).  Different software handles this differently and often helps by highlighting changes, but it's almost always faster and less error prone to use software than any other means.

# Simple Upgrades
Simple upgrades pretty much amount to two key commands run in the local repos (clones) for the MUSH and the Web-Portal:  `git pull upstream master` & `git push`

Below we detail how to do this step by step.

## Steps
1. Open your Ubunutu terminal by searching for `Ubuntu` from your start menu.

2. At the command line prompt, `cd ~/windows_home/lacunae/aresmush`

3. `git fetch -t upstream` to update your tags locally so we can target a release vs just getting the latest code (which may contain errors or unfinished features).  Tags are kind of like bookmarks in the change/commit history and Ares repos uses tags to mark the point in time that is a release, naming each tag by its version number.

4. `git pull upstream master` will fetch upstream changes from the upstream master and attempt to merge them into our master branch.

5. If there's no merge conflict, it will do a fast-forward merge and will pop you into a command line text editor called `vim` to edit the commit message.  Press `i` to get into _insert_ mode in `vim`.  This is like a way to edit like you can in `nano`.\
\
I always add into the body of these commit messages something like, "Upgrade to Ares v64" for context in case the merge goes bad, the release is bad, or what have you.  It makes it easier to tell what you should undo/rollback.

6. Press `esc` to get out of _insert_ mode so that you can give `vim` commands.

7. To save and commit the change from `vim` type `:wq` (`:w` saves, `:q` quits, and `vim` allows you to combine commands together to do things quickly.)

8. Now, let's push up these changes to github, so that when when we kick off the upgrade from the web-portal, Ares can pull down the changes to the host machine: `git push`\
\
_You will probably have to authenticate the push and github.com will check to see if you have the right permissions to push changes to our repos.  You won't initially have this, but don't sweat it, it only takes Monkey a second to give it to you and that never has to be done again\
\
Also, if you don't want to have to enter in your password over and over again each time you push, you can [setup the Git Credential Manager]()._

9. Finally, do steps 3-8 for the web-portal, but first travel to your local git repository/clone by typing `cd ~/windows_home/lacunae/ares-webportal`

# Resolving Merge Conflicts

This is best learned by shadowing someone (even multiple times if necessary), or having someone walk you through it over shared screens.  Sometimes it might require knowing our changes more intimately.  It's pretty normal on coding projects for one coder to ask another coder to handle merges around their own code, but the changes we have right now are easy enough to walk someone through and hand-off total responsibility.

# Rolling Back

Git just keeps track of changes and allows us to go back to a specific change in the history of changes for our code, but only for things that git tracks.  This is what makes git super powerful when things go wrong.  **All** setups for Ares require manually taking control of git to perform rollbacks.

TBD