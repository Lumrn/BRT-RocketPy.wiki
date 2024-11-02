# Installation guide

This guide covers installing all necessary tools to run simulations using BRT RocketPy.

## Git

Git is required for contributing to the project

**On Windows**

Option 1 (from web):

Go to the Git downloads page and install the appropriate version for your computer: [https://git-scm.com/downloads/win](https://git-scm.com/downloads/win)

Option 2 (from WinGet):

If you have WinGet installed you can run this command in PowerShell or the CommandPrompt.

`winget install --id Git.Git -e --source winget`

For both options, once it has been installed reboot your computer and check if it has been successfully installed by running this command

**Linux and macOS**

Git comes preinstalled on both systems. On macOS you may still have to run the `git` command in your terminal, you may be asked to install it.

## Python

RocketPy requires at least Python 3.9

**On Windows**

Option 1 (from web):

Go to this link: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)

Download the latest stable release for the appropriate architecture and run the installer.

Option 2 (from WinGet):

If you have WinGet installed you can run this command in PowerShell or the CommandPrompt.

`winget install -e --id Python.Python.3.13 --scope machine`

For both options, once it has been installed reboot your computer and check if it has been successfully installed by running this command

`python --version`

If the command is not recognised you need to find the Python installation folder and add its path to your PATH environment variable.

**On Linux**

Python comes preinstalled in most Linux distributions, ensure you have the appropriate version by running this command in the terminal

`python --version`

**On macOS**

If you have homebrew installed, you can install Python by running this command in your terminal

`brew install python`

A better option is to first install PyEnv which will manage multiple Python installations and more by running

`brew install pyenv`

Then reboot your terminal (this can be done on zsh by running `exec zsh`)

Now install the Python version you want by running (let's say we want to install 3.13)

`pyenv install 3.13`

Then you can either activate the version globally by running

`pyenv global 3.13`

Or you can only use it in your working directory by running

`pyenv local 3.13`

Ensure it has been installed correctly by running

`python --version`

## IPython

IPython is required for running Python notebooks using Jupyter

**On all platforms**

Run this command in your terminal

`pip install ipython`

Then verify your installation by running

`ipython --version`

## Editor or development environment

Pick any editor or development environment of your choice.

Visual Studio Code is a free and open source editor developed by Microsoft for all platforms available here: [https://code.visualstudio.com/](https://code.visualstudio.com/)

PyCharm is a free editor for students developed by JetBrains for all platforms available here: [https://www.jetbrains.com/pycharm/download/](https://www.jetbrains.com/pycharm/download/)

JupyterLab is a free and open source development environment specifically for notebooks for all platforms. It can be installed by running this command on your terminal

`pip install jupyterlab`

Then open it by running

`jupyter lab`

On Linux (not recommended) and macOS it can also be installed by running

`brew install jupyterlab`

