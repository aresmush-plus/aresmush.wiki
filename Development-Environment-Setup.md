_this is not a full development environment setup, but the minimal setup required to update a game with a fork_

# Windows
1. Enable [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10).\
    _-the first step requires that you run [powershell as a an administrator](https://www.top-password.com/blog/5-ways-to-run-powershell-as-administrator-in-windows-10/)_\
    _-when you get to choosing which distribution and version from the Windows store, pick **Ubuntu 18.04 LTS**_

    1. Then, run **Ubuntu 18.04 LTS** from the start menu or directly launch it from the store.\
  _-the first time it is run, it will install Ubuntu, so expect it to take some time and just let it run.\
  -provide a new username and password (store this somewhere safe like a password manager: e.g. LastPass or 1Password)_
    2. When the installation is successfully complete, you should see something like this:

# MAC
TBD

# Linux
TBD

# Optional Apps & Settings
You might find installing some of these apps and/or changing the following settings will make your life easier.

* Accessing the Server\
_normally you might use a web console to get onto the host machine to do things like restart the Ares server or the host machine.  The web app is using something called ssh to do it, and you can setup yourself to simply type `ssh lacunae` from your own terminal app to connect without ever logging into the host site or entering in a password.  This is actually the most secure way to access the host machine_

* Uploading/Downloading to/from the server\
_there might be instances in which some things cannot be pulled onto the server through other means, such as using git or the web portal.  In these cases, **rsync** is a great command line tool to get the job done_

* Native Copy/pasta\
_a lot of people want to use the shortcuts for copying and pasting that they normally use in the rest of their OS, which can usually be turned on in the settings/preferences of most terminal apps (what you use to access the command line)_

* Sudo greedy for password **all the time**\
_never change this for the server, but if you're sick of having to put in a password every single time you use `sudo` on your own machine, you might want to change the timeout settings so that after initially entering it in for a command, it will wait longer to require you to enter it again_

* How do I use a command in my terminal?\
_when using `man <command>` is too overwhelming, **tldr** is a great command line app for seeing common examples of how to do common things with lots of commands_

* Sick of entering in your Github username and password every time you want to push up a change?\
_git can store your username and can work with some password managers/keychain managers so that you no longer have to do this every time, but may only authorize it once for a period of time before needing to reauthorize (such as when you restart your computer)_

* Setup Ubuntu to always auto-download/install security updates\
_updating apps you have installed on your ubuntu is not required, but it's highly recommended to grab security updates (even more so for the server host machine)_

# How do I...

* Update apps I got with `apt-get`?\
\
You shouldn't have to do this normally.  However, apt-get works by storing minimal information (index) about what is available on your computer.  This means you will always want to update that index and **then** run the update or you won't be getting the latest and greatest.

* Update apps I got with `homebrew`?

