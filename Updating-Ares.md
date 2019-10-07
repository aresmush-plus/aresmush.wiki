# Introduction
In order to update Ares, we need to pull the changes down from the official `upstream` repositories into our forked repositories.

When updating a fork, git will bring down the new code locally and attempt to merge the changes into our repositories.  If we have changes that don't exist upstream, git will try to merge the changes automatically, but sometimes, it doesn't have enough information to do that safely, and this is when a merge conflict occurs.  We will have to resolve these merge conflicts ourselves, manually, by choosing what we want from the conflicting code.

This can be done with a simple text editor, but is much easier to do with specialized software that shows the changes from upstream on one side, the state of our code on the other, and the resulting merged code in the center).  Different software handles this differently and often helps by highlighting changes, but it's almost always faster and less error prone to use software than any other means.

# Simple Upgrades
TBD

# Resolving Merge Conflicts
TBD