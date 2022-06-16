``raadpy`` is a library build for ``python>=3.6`` however tested on ``python>=3.9``, we recommend updating to the latest python distribution before installing the code. We further recommend to clone [this python environment](https://github.com/nyuad-astroparticle/raad/tree/main/Conda_Environment_Installation) to download additional packages that would be useful. This step is not necessary, however.

To install ``raadpy`` there are two options, installing the latest release through ``pip``, or installing from source. 

# Installing with ``pip``

To install thorugh **PyPI** using ``pip`` open a terminal and run

```terminal
$ pip install raadpy
```

This should install the latest version of ``raadpy`` automatically. In case this doesn't work, fear not! You can install the library from source.

# Building from Source

To build ``raadpy`` from source the following tools are needed:

   1. [**Git**](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git): Is a tool to download this code to your computer from the terminal. Link points to an installation tutorial.
   2. [**pip**](https://pypi.org/project/pip/): This is PyPI's package manager.

If the above is installed on your system then proceed with the following:

## Download the code

Open a terminal (Linux and MacOS), or a Powershell (Windows), and use the ``cd`` and ``ls`` (``dir`` in Windows) commands to navigate to the folder you want to download ``raadpy``'s source code. You can download it by running the following

```terminal
$ git clone https://github.com/nyuad-astroparticle/raadpy.git
$ cd raadpy/
```

After that you should have a directory called ``raadpy`` that contains the contents of this repo, and with the second command you should be in it.

## Make sure setuptools are up-to-date

To ensure that the tools you need to build the library are up to date run this next

``` terminal 
$ python3 -m pip install --upgrade pip setuptools wheel build
```

## Build and install the ``raadpy``

Next we will build ``raadpy`` by running

```terminal
$ python3 -m build
```

and we will install by running 

```terminal
$ pip install .
```

The "." at the end is important as it specifies that we want to install whatever is in the current directory. And *voila!* You should have ``raadpy`` successfully installed.
