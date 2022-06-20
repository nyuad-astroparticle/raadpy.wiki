![raadpy](https://img.shields.io/badge/raadpy-Active-green?style=for-the-badge)

![Format](https://img.shields.io/pypi/format/raadpy?style=flat-square) 
![PyPI Release](https://img.shields.io/pypi/v/raadpy?style=flat-square)
![PyPI - Python Version](https://img.shields.io/pypi/pyversions/raadpy?style=flat-square)
![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/nyuad-astroparticle/raadpy?style=flat-square)
![GitHub](https://img.shields.io/github/license/nyuad-astroparticle/raadpy?style=flat-square)

# Welcome to the raadpy wiki!

This is a python package with the necessary libraries to conduct an analysis of the raw data obtained from the RAAD detector onboard the Light-1 cubesat mission.

In this wiki you can find everything from installation instructions to tutorials on how to use this package in multiple ways to conduct an analysis for the Light-1 mission.

# Complete python documentation

Do you want documentation of every function, it's inputs, outputs, and source code? You can find it in an easily manageable way here: [https://nyuad-astroparticle.github.io/raadpy](https://nyuad-astroparticle.github.io/raadpy)

# I need help!

If you need resources about performing an analysis with raadpy here are some very useful links:

1. [Accessing and working on the RAAD Workstation or the Arneodolab HPC](https://github.com/nyuad-astroparticle/raad#readme)
2. [Work with Git on an analysis in your or the Lab's computers](https://github.com/nyuad-astroparticle/raad/blob/main/QUICKSTART.md)
3. [Install the python environment for the analysis using conda](https://github.com/nyuad-astroparticle/raad/blob/main/Conda_Environment_Installation/README.md)
4. [Install ``raadpy`` on your computer](https://github.com/nyuad-astroparticle/raadpy/wiki/Installation)
5. [Learn how to use ``raadpy`` for various analyses](https://github.com/nyuad-astroparticle/raadpy/wiki/Tutorials)
6. [Full ``raadpy`` documentation](https://nyuad-astroparticle.github.io/raadpy)

# What can you do with ``raadpy``?

Here are some of the things you can do with ``raadpy``. Clicking the link will take you to tutorials on how to do any of these tasks.

1. [Load arrays of events from filenames](https://github.com/nyuad-astroparticle/raadpy/wiki/Tutorials#load-arrays-of-events-from-filenames): ``raadpy`` can load different types of ecents, from lightning strikes to TGF events, to locations of the satellite, etc. Basically there is built-in support for everything that has longitude, latitude, and a timestamp. These arrays have extra features, such as automatic precision in storing timestamps and easy to use conversion between timestamp formats.
2. [Plot events on interactive maps](https://github.com/nyuad-astroparticle/raadpy/wiki/Tutorials#plot-events-on-interactive-maps): After loading types of events one can plot them on interactive globes that can be exported as animations, interactive html files, or simply publication quality plots
3. [Automatically obtain lighting strikes near events](https://github.com/nyuad-astroparticle/raadpy/wiki/Tutorials#automatically-obtain-lighting-strikes-near-events): Given a set of events (such as TGF events) ``raadpy`` can automatically detect nearby lightnings and download them in a python friendly format for computation.
4. [One-line reading of the Light-1 payload buffers](https://github.com/nyuad-astroparticle/raadpy/wiki/Tutorials#one-line-reading-of-the-light-1-payload-buffers): the package can be used to decode the binary files from the buffers with 1 line of python code.
5. [Easy timestamp correction](https://github.com/nyuad-astroparticle/raadpy/wiki/Tutorials#easy-timestamp-correction): We all know what happened with the timestamps and the PPS signal. ``raadpy`` offers a simple way to estimate the timestamp using the order of the data in the payload buffers. 

These are only some things that the library can do, for a full list of the functions and capabilities please look at the [source code](https://github.com/nyuad-astroparticle/raadpy/tree/main/src/raadpy).