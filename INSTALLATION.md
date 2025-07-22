# Installlation

## Requirements
The package requires Python 3.8 or newer. Python dependencies should be handled automatically on installation.

*XDSkappa* uses binaries from XDS package, which has to be installed separately, and uses different license. The XDS binaries (e.g. `xds_par` and `xscale_par`) have to be callable from the command line. Control files for *GNUplot* are generated for plotting various data processing statistics.

The package is heavily tested in Linux, it might work at macOS. In Windows, Window subsystem for Linux  (WSL) can be used.

## Installation
*XDSkappa* is standard Python package, therefore standard Python procedures can be used for installation. 

When Python3 is installed, recommended installation is using `pip`: 

```
pip3 install xdskappa-0.6.1-py3-none-any.whl
```

This is Python's packaging system, so also installs any potentially missing modules. *XDSkappa* will be installed for everybody, so you will probably need a root access (e.g. use `sudo`).


*Note:* `pip` is part of standard Python distribution, however, in some Linux distributions it might not be part of `python3` package; e.g. in Debian, you need also package `python3-pip`.

*Note 2:* In some systems, the `3`-suffix might not be needed. You can make sure of version being used by `python --version` or `pip --version`.

### Installation from Zenodo
If you downloaded the code from Zenodo, you don't have correct Git repository and software version cannot be automaticaly determined. To define the version manually, you need to set enviroment variable `SETUPTOOLS_SCM_PRETEND_VERSION`.

### Installation without root access

You can also install the package in userspace; e.g. you don't need root access, but nobody else in the system can use the package (unless they install it too):

```
pip3 install --user xdskappa-0.6.1-py3-none-any.whl
```

Now, *XDSkappa* is installed in `~/.local` folder. The run scripts (listed in *Available jobs*) are located in `~/.local/bin`, so we need to make it part of enviromental variable `PATH`. In `bash`:

```
export PATH=~/.local/bin:$PATH
```

You can put this command into your `~/.bashrc`, so it is applied automatically on log in.


### Custom path
There are multiple ways, how to achieve this. Here, we describe virtual environments, which allows also specifying Python version and isolation from other Python packages. There are various flavours to this, further is used `venv` which is part of standard Python installation.

First, we need to create the virtual environment:
```shell
python3 -m venv xdskappa
```
This will create a folder `xdskappa` with the virtual environment. Now we need to activate it.

In linux (bash):
```shell
source xdskappa/bin/activate
```

You should see name of the activated environment in your prompt (`(xdskappa) $`). Now, we can install the `xdskappa` package the same way as before:
```shell
pip3 install ./xdskappa-0.6.1-py3-none-any.whl
```

To close the activated environment call:
```shell
deactivate
```

Now to start using of the selected version of `xdskappa` by activating its environment again. Alternatively, you can point your `PATH` to `xdskappa/bin`.

### Enviromental Module
An example module file is provided in file `modulefile-sample`. The example file expects both XDS and Python handled by the Modules too. If any of those is not loaded, the newest version is loaded. However, if a different version of XDS or Python is loaded before loading *XDSkappa*, that one is used and stays loaded after *XDSkappa* unloading.

To install:
1. Install *XDSkappa* to custom path using [Virtual enviroment](Custom path)
2. Download the [example module file]()
3. Edit the file appropriately. Mainly you want to adjust content of `prefix` variable to the location of the virtual environment.
4. Place in `~/.local/share/Module`

