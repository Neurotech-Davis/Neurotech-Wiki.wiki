# Python3 installation guide:
## MacOS
- We personally recommend using [Homebrew](https://brew.sh/#install), a package manager that handles package download and installations
- Follow the following commands to install , python and some libraries.
> `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"` : Installs Homebrew.\
> `export PATH="/usr/local/opt/python/libexec/bin:$PATH"` : This sets up the Path variable so that your command line can find python.\
> `brew install python` : This will install python3.\
> `python --version` : This will tell you what your current python version is.\
> `pip install numpy` : Installs numpy.\
> `pip install seaborn` : Installs Seaborn.\
> `pip install matplotlib` : Installs matplotlib. 

If you want to use any additional packages, visit [PyPi](https://pypi.org). This is the python package index where you can find installation instructions and documentation for packages. (Make sure to check which version you want before installation) 

## Windows
- I have 