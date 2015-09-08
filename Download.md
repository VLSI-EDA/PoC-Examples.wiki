Table of Content:
--------------------------------------------------------------------------------
 - [Download the Examples as an Archive from GitHub](#download-the-examples-as-an-archive-from-github)
 - [Downloading the Examples with `git clone`](#downloading-the-examples-with-git-clone)
	1. [Linux](#linux)
	2. [Windows (PowerShell)](#windows-powershell)

--------------------------------------------------------------------------------

**The PoC-Examples Collection** can be downloaded as an archive or cloned with `git clone`.

    Protocol    URL
    ----------------------------------
    SSH         ssh://git@github.com:VLSI-EDA/PoC.git
    HTTPS       https://github.com/VLSI-EDA/PoC-Examples.git

> All Windows command line instructions are intended for **Windows PowerShell**,
> if not marked otherwise. So executing the following instructions in Windows
> Command Prompt (`cmd.exe`) won't function or result in errors! See the
> [Requirements](Requirements) wiki page on where to download or update PowerShell.

## Download the Examples as an Archive from GitHub

The latest `master` branch can be downloaded as a [zip-file][download] on the
repository's [main page][poc_ex].

 [download]: https://github.com/VLSI-EDA/PoC-Examples/archive/master.zip
 [poc_ex]:   https://github.com/VLSI-EDA/PoC-Examples


## Downloading the Examples with `git clone`

The following commands create a `PoC-Examples\` folder and clone the repository onto a
local computer's drive. See the [Cloning a Repository](https://help.github.com/articles/cloning-a-repository/)
article on GitHub for more details. The GitHub documentation will use the remote
name `github` instead of git's default name `origin` in all references.

##### Linux:

```Bash
cd <GitRoot>
git clone --recursive git@github.com:VLSI-EDA/PoC-Examples.git PoC-Examples
cd PoC-Examples
git remote rename origin github
```

##### Windows (PowerShell):

```PowerShell
cd <GitRoot>
git clone --recursive git@github.com:VLSI-EDA/PoC-Examples.git PoC-Examples
cd PoC-Examples
git remote rename origin github
```

**Note:** The option `--recursive` performs a recursive clone operation for all
linked [git submodules][git_submod]. An additional `git submodule init` and
`git submodule update` call is not needed anymore. 


[git_submod]: http://git-scm.com/book/en/v2/Git-Tools-Submodules
