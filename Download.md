## Table of Content:
 - [Download the Examples as an Archive from GitHub](#download-the-examples-as-an-archive-from-github)
 - [Downloading the Examples with `git clone`](#downloading-the-examples-with-git-clone)
	1. [Linux](#linux)
	2. [Windows (PowerShell)](#windows-powershell)

------
**The PicoBlaze-Examples** can be downloaded as a [zip-file][download] or cloned with `git clone`.

| **Protocol**  | **URL**                                               |
|---------------|-------------------------------------------------------|
| SSH           | ssh://git@github.com:Paebbels/PicoBlaze-Examples.git   |
| HTTPS         | https://github.com/Paebbels/PicoBlaze-Examples.git     |

> All Windows command line instructions are intended for **Windows PowerShell**, if not marked otherwise. So executing the following instructions in Windows Command Prompt (`cmd.exe`) won't function or result in errors! PowerShell is shipped with Windows since Vista. See the [requirements](Requirements) wiki page on where to download or update PowerShell.

 [download]: https://github.com/Paebbels/PicoBlaze-Examples/archive/master.zip

## Download the Examples as an Archive from GitHub

The latest `master` branch can be downloaded as a [zip-file][download] on the repository's [main page][pb_lib].

 [pb_lib]: https://github.com/Paebbels/PicoBlaze-Library


## Downloading the Examples with `git clone`

The following commands create a `PicoBlaze-Examples/` folder and clone the repository onto a local computer's drive. See the [Cloning a Repository](https://help.github.com/articles/cloning-a-repository/) article on GitHub for more details. The GitHub documentation will use the remote name `github` instead of git's default name `origin` in all references. See section [Renaming remotes](#renaming-remotes) for details.

##### Linux:

    cd <GitRoot>
    git clone --recursive git@github.com:Paebbels/PicoBlaze-Examples.git PicoBlaze-Examples
    cd PicoBlaze-Examples
    git remote rename origin github

##### Windows (PowerShell):

    cd <GitRoot>
    mkdir lib
    git clone --recursive git@github.com:Paebbels/PicoBlaze-Examples.git PicoBlaze-Examples
    cd PicoBlaze-Examples
    git remote rename origin github

**Note:** The option `--recursive` performs a recursive clone operation for all integrated [git submodules][git_submod]. An additional `git submodule init` and `git submodule update` is not needed anymore. 


[git_submod]: http://git-scm.com/book/en/v2/Git-Tools-Submodules
 


## See also

 - [Requirements](Requirements)
 - [Installation](Installation)
 - [Change Log](Changes)
