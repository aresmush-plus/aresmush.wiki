_this is not a full development environment setup, but the minimal setup required to update a game with a fork\
\
keep in mind that development environment setups take some work to get up and running, but you only have to do it once_

# Minimal
This setup will provide the bare bones of what is required to update the game with a fork.

## Windows
1. Enable [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10).\
    _-the first step requires that you run [powershell as a an administrator](https://www.top-password.com/blog/5-ways-to-run-powershell-as-administrator-in-windows-10/)_\
    _-when you get to choosing which distribution and version from the Windows store, pick **Ubuntu 18.04 LTS**_
 
    1. Then, run **Ubuntu 18.04 LTS** from the start menu or directly launch it from the store.\
  _-the first time it is run, it will install Ubuntu, so expect it to take some time and just let it run.\
  -provide a new username and password (store this somewhere safe like a password manager: e.g. LastPass or 1Password)_
    2. When the installation is successfully complete, you should see something like this:\
\
[[/assets/images/dev_env_setup/windows/windows-WSL-install-complete.png||WSL Install Complete]]

2. Get your linux in shape by looking at [Update and Upgrade for Ubuntu](#Update-and-Upgrade-for-Ubuntu)!  This will grab any updates for your Ubuntu and the apps already installed on it.

    1. Install [Homebrew for Linux](#install-homebrew-for-linux)
    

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

1. Install [Homebrew](https://docs.brew.sh/Homebrew-on-Linux):  `sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"`\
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
