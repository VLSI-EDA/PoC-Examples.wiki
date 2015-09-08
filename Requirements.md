Table of Content:
--------------------------------------------------------------------------------
 - [Dependencies](#dependencies)
	1. [Pile of Cores](#pile-of-cores-poc)
 - [Common Requirements](#common-requirements)
	- [Additional Requirements on Linux](#additional-requirements-on-linux)
	- [Additional Requirements on Windows](#additional-requirements-on-windows)
 - [Optional Tools](#optional-tools)
	- [For Linux](#for-linux)
	- [For Windows](#for-windows)

--------------------------------------------------------------------------------

## Dependencies

**The PicoBlaze-Examples Collection** depends on:

 1. [**The PoC-Library**][poc], a platform independent HDL library.


All dependencies are available as GitHub repositories and can be downloaded via the `git clone` command. Alternatively, zip-files are offered by GitHub to download the latest `master` branches.


#### 1. Pile of Cores (PoC)

[The PoC-Library][poc] is used for it's common VHDL packages to extend VHDL's `std` and `IEEE` packages with addition enums, records and functions. The PoC-Examples Collection provides examples around these PoC packages and generic modules, to show how they can be used and configured.

 [poc]:      https://github.com/VLSI-EDA/PoC


## Common Requirements:

 - Programming languages and runtimes:
	- [Python 3][python] (&ge; 3.4):
	     - [colorama][colorama]
 - Synthesis tool chains:
     - Xilinx ISE 14.7 or
     - Xilinx Vivado 2014.x or
     - Altera Quartus II 13.x
 - Simulation tool chains:
     - Xilinx ISE Simulator 14.7 or
     - Xilinx Vivado Simulator 2014.x or
     - Mentor Graphics ModelSim Altera Edition or
     - Mentor Graphics QuestaSim or
     - [GHDL][ghdl] and [GTKWave][gtkwave]

 [python]:		https://www.python.org/downloads/
 [colorama]:	https://pypi.python.org/pypi/colorama
 [ghdl]:		https://sourceforge.net/projects/ghdl-updates/
 [gtkwave]:		http://gtkwave.sourceforge.net/

##### Additional Requirements on Linux:

 - Debian specific:
	- bash is configured as `/bin/sh` ([read more](https://wiki.debian.org/DashAsBinSh))  
      `dpkg-reconfigure dash`


##### Additional Requirements on Windows:

 - PowerShell 4.0 ([Windows Management Framework 4.0][wmf40])
    - Allow local script execution ([read more][execpol])  
      `PS> Set-ExecutionPolicy RemoteSigned`
    - PowerShell Community Extensions 3.2 ([pscx.codeplex.com][pscx])

 [wmf40]:   http://www.microsoft.com/en-US/download/details.aspx?id=40855
 [execpol]: https://technet.microsoft.com/en-us/library/hh849812.aspx
 [pscx]:    http://pscx.codeplex.com/

## Optional Tools:

##### For Linux:

 - [Generic Colouriser][grc] (grc) &ge;1.9
	 - Git repository on GitHub -> [https://github.com/garabik/grc](https://github.com/garabik/grc)
	 - *.deb package for Debian -> [http://kassiopeia.juls.savba.sk/~garabik/software/grc/](http://kassiopeia.juls.savba.sk/~garabik/software/grc/)

 [grc]:     http://kassiopeia.juls.savba.sk/~garabik/software/grc.html


##### For Windows:

 - [posh-git][posh_git] - PowerShell integration for Git  
   Installing posh-git with [PsGet][psget] package manager: `Install-Module posh-git`
 
 [psget]:		http://psget.net/
 [posh_git]:	https://github.com/dahlbyk/posh-git
 