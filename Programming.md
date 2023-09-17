# Python3 installation guide:
## MacOS
* We personally recommend using [Homebrew](https://brew.sh/#install), a package manager that handles package download and installations
* Follow the following commands to install , python and some libraries.
> `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"` : Installs Homebrew.\
> `export PATH="/usr/local/opt/python/libexec/bin:$PATH"` : This sets up the Path variable so that your command line can find python.
The following commands will install python along with some libraries: 
```
brew install python
python --version
pip install numpy
pip install seaborn
pip install matplotlib
```
We strongly reccomend that you use [Visual Studio code](https://code.visualstudio.com) as it has plenty of free plugins that make development in python easier.

If you want to use any additional packages, visit [PyPi](https://pypi.org). This is the python package index where you can find installation instructions and documentation for packages. (Make sure to check which version you want before installation) 

## Windows
* Environment setup has a couple more steps on Windows
* **Open command prompt as an administrator**
* Run `wsl --install` to install WSL2.
  * _Restart your computer after the step._
* At this point you should be able to run `wsl` in your command prompt which should start a linux vm.
  * _If this is not the case please reach out to anyone on the projects division to debug platform related issues._
* You can now use the same commands as above for MacOS to install python and all the related dependencies
* Install [Visual Studio code](https://code.visualstudio.com) and run `code .` in your command prompt; `code .` should open up VScode where you can write all your python code.
  * WSL should detect that you are trying to open VScode, it will install the virtualized version of it automatically and open the desktop VScode client.
