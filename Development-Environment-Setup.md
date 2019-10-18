_keep in mind that development environment setups take some work to get up and running, but you only have to do it once_

# Minimal
This setup will provide the bare bones of what is required to update the game with a fork.

## Windows
1. Enable [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10).\
    _-the first step requires that you run [powershell as a an administrator](https://www.top-password.com/blog/5-ways-to-run-powershell-as-administrator-in-windows-10/)_\
    _-when you get to choosing which distribution and version from the Windows store, pick **Ubuntu 18.04 LTS**_
 
    1. Then, run **Ubuntu 18.04 LTS** from the start menu or directly launch it from the store.\
  _-the first time it is run, it will install Ubuntu, so expect it to take some time and just let it run.\
  -provide a new username (use the same username that you use for windows) and password (can be anything) and store them somewhere safe like a password manager: e.g. LastPass or 1Password_
    2. When the installation is successfully complete, you should see something like this:\
\
[[/assets/images/dev_env_setup/windows/windows-WSL-install-complete.png||WSL Install Complete]]

2. Get your linux in shape by looking at [Update and Upgrade for Ubuntu](#Update-and-Upgrade-for-Ubuntu)!  This will grab any updates for your Ubuntu and the apps already installed on it.

    1. Install [Homebrew for Linux](#install-homebrew-for-linux)
    2. Install latest `git` to work with repositories: `brew install git`

3. Let's [make it so you can copy/paste in the default command line app](#enable-copy-paste-wsl) using `Ctrl+Shift+C`/`Ctrl+Shift+V` 

4. [Prep location for forks on file system](#prep-wsl-file-system)

5. Make [local copies](#clone-forks) (clones) of the forks

6. [Configure git](#configure-git)

7. [Configure ssh](#configure-ssh) so that you can connect to the host machine from your terminal app using a command like `ssh lacunae`

8. [Install Meld](#install-a-diffing-application-for-merge-conflicts) to deal with merge conflicts.

9. [Install borg](#install-borg-for-backups) to take full backups.

## macOS
TBD

# Linux
TBD

----

# Contribute
This setup will provide a sane (one day, optimal), free development environment for working with all the components of the Ares web portal and mush.

## Windows
TBD

## macOS
TBD

## Linux
TBD

----

# How to do...

<details>
  <summary><b><a name="update-and-upgrade-for-ubuntu"></a>Update and Upgrade for Ubuntu</b></summary>

\
Ubuntu needs to update the apps and versions of those apps it knows about (update i's index) before it can upgrade and get the latest, so you will always need to run two commands.

_Update the index_ - `sudo apt update`

_Upgrade everything that's already installed_ - `sudo apt upgrade`
</details>


<details>
  <summary><b><a name="install-homebrew-for-linux"></a>Install Homebrew for Linux</b></summary>

\
Ubuntu has a native package manager called `apt`/`apt-get` that allows you to install apps, but sometimes it doesn't have the most up to date and sometimes it does.  Homebrew is an easy to use package manager for macOS and Linux that will download and install apps for you with a single command.

1. Install [Homebrew](https://docs.brew.sh/Homebrew-on-Linux):\
`sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"`\
_brew will tell you to do some stuff at the end of the installation.  After you do the things it says, proceed to the next step_
2.  Add these lines to the end of `~/.bash_profile` with the `nano` command line text-editor app:
    1.  `nano ~/.bash_profile`
    2.  Scroll down to the bottom with the arrow keys.
    3.  Paste in the following lines:\
    `export MANPATH="/home/linuxbrew/.linuxbrew/share/man:${MANPATH}"`\
    `export INFOPATH="/home/linuxbrew/.linuxbrew/share/info:${INFOPATH}"`
    4.  `Ctrl+x` to exit.  When prompted to save the modified buffer, `y` then `enter` (this just means would you like to save your changes)
    5.  Install some things that Homebrew needs:\
    `sudo apt-get --assume-yes install build-essential curl file`
</details>


<details>
  <summary><b><a name="enable-copy-paste-wsl"></a>Enable Copy/Paste in WSL default app...</b></summary>

\
You might have to do this for _Defaults_, not just _Properties_ as the [instructions](https://www.howtogeek.com/353200/how-to-enable-copy-and-paste-keyboard-shortcuts-in-windows-10s-bash-shell/) indicate.
</details>


<details>  <summary><b><a name="prep-wsl-file-system"></a>Prep WSL file system</b></summary>

\
For less context and more action, skip down to the steps section. ;)

The WSL file system co-exists with other Windows files on its file system, but it is situated in a special area because it can only be interacted with by Ubuntu (your linux OS) and linux applications.  In order to use Windows text editors and such with your files, you need to have those files located outside of the WSL file system area (aka, somewhere on your normal Windows drive that isn't WSL).

You can access your Windows files from your Ubunutu/linux command line which we will do through the course of this section.

To start out, we will do all of our work in `%USERPROFILE%/Documents/git` which, when you put this path in the top bar of your File Explorer and press `enter` will take you to `C:\Users\<current_windows_username>\Documents\git` (it will not take you there if the git folder/directory does not exist, but we will make it). `%USERPROFILE%` is just like a Windows path shortcut for the current users area where a bunch of user info is stored (Downloads, Documents, Pictures, etc), and when you press `enter`, Windows will automatically expand that shortcut/variable.

### Steps
1. Copy the full path for your `Documents` directory (e.g. `C:\Users\<current_windows_username>\Documents`)
2. In your WSL/Ubuntu terminal app, use the `wslpath` command line tool to get the equivalent path in Ubuntu:\
\
    `wslpath <ctrl+shift+v to paste the full Windows style path in your clipboard>`
3. `cd <the-path-given-to-you-by-step-2>` to change your directory (aka: travel to that directory)
4. `ln -s $(pwd) ~/windows_home` to create a symbolic link (aka symlink) to your Windows 'home' directory in your linux home directory (`~`) so later you can get there easily.  It's like a fancy Windows shortcut, but we won't go over what you can do with that here.
5. `mkdir -p git/lacunae` to make the `git` directory and the `lacunae` sub-directory we will be cloning the fork repositories into
6. `cd git/lacunae` to go to the `lacunae` directory/folder we just created
7. `ln -s $(pwd) ~/lacunae` to create a symlink to your Windows git files in your linux home directory.
</details>


<details>  <summary><b><a name="clone-forks"></a>Clone forked repositories</b></summary>

\
When we work on the code, we work on it on our machine (in our local repository), then push it up to github to our Github repository (a repository is just a name for what stores the code.  A fork is a type of repository that was made from another repository and allows us to get updates and push contributions to the main Ares repositories.  Using version control in general gives us a buffer against mistakes and makes sure that if our computer gets compromised, we've still got a central backup.  It also allows multiple people to work on the same code without worrying about stomping on each other's changes because git helps with that.

When the game updates, it will pull down the code from our github repository (the fork) onto the machine that we host the game on (in the case of Lacunae, this is a Digital Ocean droplet).  If you want to learn more about upgrading, you can find a comprehensive explanation in the upgrade documentation.

1. To get a local repository on our machine, we _clone_ the `aresmush` Github fork/repository down to our machine:\
`git clone https://github.com/fuzzyweapon/aresmush.git`
2. `git clone https://github.com/fuzzyweapon/ares-webportal.git` to grab the `ares-webportal` repository
3. When cloning down a fork repository, it isn't setup to pull down changes from the upstream repository (where everyone, fork or not, gets their updates from), so we need to add what's called a remote:\
`cd aresmush && git remote add upstream https://github.com/AresMUSH/aresmush.git && cd ..`
4. Now let's do the same thing for our local clone of the web portal fork:\
`cd ares-webportal && git remote add upstream https://github.com/AresMUSH/ares-webportal.git && cd ..`
</details>


<details>  <summary><b><a name="configure-git"></a>Configure Git</b></summary>

\
When you make changes and record them with git (commit them), git attaches a name to that commit, and needs an email that is associated with the service you will be using to host the repository.  We host ours on https://www.github.com, so go ahead and head there to create an account if you'd like to be able to upgrade the MUSH or web-portal.

1.  Create an account at https://www.github.com

2. `git --global config user.name "<whatever you want>"` to setup what shows up for any changes, updates, etc.  For instance, it's convention and best to use your real name, but you could use a moniker like `fuzzyweapon` instead if you are uncomfortable with that.

3. `git --global config user.email "<email used for github account>` to setup which account commits, changes, etc, git will use.  This must match the email you used for your github account in step 1.

4. `git config --global core.autocrlf true`\
Windows and *nix systems (macOS, Ubuntu, etc) use different line ending special characters to break up lines (line breaks).  In Windows these are called CRLF.  In the other systems it is called LF, and since we deploy and run our server on linux systems, we should make sure that we commit LF files.  This setting means that when you open stuff in your Windows editors, they will have CRLF and display correctly in your Windows based editor, but when they are committed, git will automatically convert the line endings to LF for you.  You might even see a warning about it after setting this, but this is not a bad warning!
</details>


<details>  <summary><b><a name="configure-ssh"></a>Configure SSH</b></summary>

\
To access the machine (aka droplet in our case) that the server and web-portal is hosted on, it's safest to use ssh from your Ubuntu terminal app.  We're going to configure things so all you have to do is type `ssh lacunae` and you'll be taken straight in without a password.  Doing this and turning off passwords to login is the safest way to login and keep the server safe.

1. `cd ~/windows_home`
2. `mkdir .ssh`
3. `cd .ssh && pwd` to go to the `.ssh` directory and print out the current path.  Save this path for later, label it as the `WINDOWS SSH DIRECTORY` as we will use that terminology later to refer to it.  We will backup your keys in this location in case you have to ever upgrade a major version of Ubuntu (which destroys and recreates the linux file system).
4. `cd ~` to go back to your user home directory for Ubuntu.
5. `mkdir .ssh && chmod 700 .ssh` to make the `.ssh` directory and then give it the right permissions.
6. `ssh-keygen -t rsa -b 4096 -C "<your email address>"` to generate a new ssh key pair (public and private) into the `~/.ssh` directory.
7. `cd ~/.ssh && chmod 600 id_rsa && chmod 644 id_rsa.pub` to go to the `.ssh` directory and set the correct file permissions for the two keys that were just generated (only necessary if you are moving backed up keys into Ubuntu.  These permissions should be set correctly if you generated them with `ssh-keygen`.
8. `cp ~/.ssh/id_rsa* <WINDOWS SSH DIRECTORY from step 15>` to backup your existing keys to your Windows file system so that you save yourself some trouble.
9. `cat ~/.ssh/id_rsa.pub` to print out the public key to the terminal app.  You will need to put this into github if you wish to use ssh (instead of https) for git interactions with github (pushing changes, getting changes, etc).  You will need to put this on the host machine if you want to ssh into that machine, which is what we're trying to do now.
</details>


<details>
  <summary><b><a name="install-a-diffing-application-for-merge-conflicts"></a>Install Meld for merge conflicts</b></summary>

\
Merge conflicts are much easier to resolve with GUI tools, so let's install one that is made for all OSes called Meld.

1. Go to the [Meld website](https://meldmerge.org/)
2. Scroll down, download, and install the application for your OS.\
_If you have a WSL setup, install Meld for Windows, **not** linux._
3. Now let's setup your WSL instance so when git hits a merge conflict, it will launch Meld automatically:
  1. In WSL: `git config --global -e` to edit your git config.
  2. Copy/paste the following into the bottom of the file (remember you can use `ctrl+shift+v` to paste when using the default terminal app):
```
# ------------------ M E R G E -------------------------

[merge]
    tool = meld

[mergetool "meld"]
    path = /mnt/c/Program\\ Files\\ \\(x86\\)/Meld/Meld.exe
    cmd = meld --auto-merge \"$LOCAL\" \"$BASE\" \"$REMOTE\" --output \"$MERGED\" --label \"MERGE (REMOTE BASE MY)\"
    trustExitCode = false

[mergetool]
    # don't ask if we want to skip merge
    prompt = false

# ------------------ D I F F -------------------------

[diff]
    tool = meld
    guitool = meld

[difftool "meld"]
    path = /mnt/c/Program\\ Files\\ \\(x86\\)/Meld/Meld.exe
    cmd = meld \"$LOCAL\" \"$REMOTE\" --label \"DIFF (ORIGINAL MY)\"
    trustExitCode = false
```
</details>


<details>
  <summary><b><a name="install-borg-for-backups"></a>Install borg for backups</b></summary>

\
There are a few things that could be used for backups, a cloud sync service like Google Drive or Dropbox, but these aren't really designed for our purposes and so automating backups to these kinds of services causes a lot of friction, effort, and sub-optimal results for our needs.  We really just want something that is space efficient and allows us to jump back in time if something goes wrong.

We could use rsync to create backups and then upload them somewhere like Google Drive, but there are a few [disadvantages](https://jstaf.github.io/2018/03/12/backups-with-borg-rsync.html).  It's pretty simple and would make for a great candidate to take backups and then sync them to a cloud provider like Google Drive or Dropbox if only rsync backups didn't chew up so much space.

So we're going to use borg backup.  Vaguely like git, borg works with repositories.  Inside the repositories, instead of storing the files directly, like git, it stores snapshots (what it calls archives).  This keeps everything very efficient.  And a few helper commands will be installed and provided to do the key things non-coder admin really need to do to make using it easier and faster.

We'll be hosting/storing these backups on a new service called borgbase to host our repository (like the equivalent of github which we use for code).  While this service makes hosting borg repos easier, it might not be around forever, so we might end up duplicating backups to a more user friendly cloud service as a backup in the long run.

This backup will be taking a backup of anything important for the configuration of the machine (droplet) so that rolling back to an earlier time will be fast and not require us to set up Ares on the machine if there's a bad OS update or the droplet gets destroyed.  Although taking a snapshot of (almost) the entire machine, including the code which we already have on Github, is doubling up on how we backup things, this will provide a simpler way of rolling back that does not require manipulating the git repositories, which will be good in a real pickle and some helper commands provided for non-coding admin, will help them get the server back up and running quickly if a coder isn't available.  This will rollback all data on the machine when it comes to Ares and host machine configuration (including scene logs, etc).  It should be considered the nuclear option, because a lot of the time, things can be resolved without losing any data, even in the case of a bad update.

Forks have an additional things to consider, but this will be covered in the more comprehensive [backups](#backups) documentation.

_if you want to install multiple things at once with brew, you can use the following command pattern `brew install <app> <app2> <app3> ...` but sometimes brew installed apps have instructions after you install them, so I like to do them one by one_
1. `brew install pyenv` - python 2.7 comes on most machines by default, but it's not a good idea to uninstall it.  pyenv will help manage multiple python installations safely.
2. pyenv needs to be able to see zlib headers where homebrew installed them to install python:
```
export LDFLAGS="-L/usr/local/opt/zlib/lib"
export CPPFLAGS="-I/usr/local/opt/zlib/include"
```
3. `sudo /home/linuxbrew/.linuxbrew/bin/pyenv install 3.7.4` - install python 3.7.4 (latest 3.7 version at this time).
3. `

</details>