Welcome to the aresmush wiki for Lacunae.

We're keeping some stuff here for reference.

# Development Environment Setup
## Why
It's not recommended to make direct changes to a live game regardless of using a fork or not.  This leads to increased downtime, more difficult recoveries, and more.  Typical development takes the 
The development environment setups are not user friendly and never will be, but you can get more friendly with them over time.  We've chosen environments that change as little as possible between the different OSes (Windows, MAC, and Ubuntu \[our flavor of linux\]).  While this cannot eliminate all surprises, it does mean for less surprises when your changes go live.  It also means the community of developers are better setup to help each other and build common knowledge.

These environments and tools will be daunting at first, but do not be afraid to mess up and ask for help.  It's the best way to learn and grow more confident. :)

_If any part of this documentation is missing, incorrect, outdated, please change it!_

## Windows
There are several different environment setups for Windows, but ours focuses on what is easiest for the user to setup, maintain, and troubleshoot.  This might surprise you, but trust me, it's better than the alternative.

This will run a simulation (virtualization) of our linux flavor on Windows, so unless you are using it for other purposes (like running or writing scripts), or doing lots of rapid development iteration, it's best to keep it off instead of running in the background, hogging your resources.

1. Enable [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
    * _the first step requires that you run [powershell as a an administrator](https://www.top-password.com/blog/5-ways-to-run-powershell-as-administrator-in-windows-10/)_ 
    * _when you get to choosing which distribution and version from the Windows store, pick **Ubuntu 18.04 LTS**_
2. Run Windows Subystem for Linux.

----

* pulling new tags from upstream - `git fetch upstream "refs/tags/*:refs/tags/*"`
* add remote for upstream - `git remote add <.git url>`
* update fork (merge style) - `git pull upstream master`