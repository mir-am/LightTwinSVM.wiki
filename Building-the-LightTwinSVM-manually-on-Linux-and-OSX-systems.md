
I highly recommend "setup.sh" script for installing the LightTwinSVM program automatically. It does all the necessary steps for installing the program. However, for some reasons like installation issues using the setup script, you may need to follow installation steps to install the program manually.
In this page, a step-by-step guide is written for manual installation of the LightTwinSVM program on **Linux** and **OSX** systems.

**A note for OSX users:** Before proceeding this guide, make sure that [Apple XCode](https://developer.apple.com/xcode/) is installed on your OSX system.

**Support:** If you have encountered an error or problem during the building process, please follow the support instructions [here](https://github.com/mir-am/LightTwinSVM#support) to contact the program's maintainer.

### Step 1:
First of all, you need to make sure that Python 3.5 or newer is installed on your system. In order to do so, run the following command in the terminal:

```
python3 --version
```

If Python 3 is not present on your system, you should be able to find a guide on the internet which explains how to install Python 3 on a particular platform.

### Step 2:
Run the following command to clone LightTwinSVM repository to a directory of your interest:

```
git clone https://github.com/mir-am/LightTwinSVM.git && cd LightTwinSVM
```

Please keep in mind that for the rest of this guide, it is assumed that your working directory in the terminal is "../LightTwinSVM".

### Step 3:
As mentioned [here](https://github.com/mir-am/LightTwinSVM#dependencies), LightTwinSVM depends on several Python packages to work. Therefore, you need to make sure that the [pip tool](https://pypi.org/project/pip/) is installed on your system for installing required Python packages. Run the following command to check the installation of the pip tool on your system:

```
pip3 --version
```

If the pip tool is not available on your system, check out its official [documentation](https://pip.pypa.io/en/stable/installing/) for the installation procedure. Moreover, it is suggested to update the pip tool to the latest version by running the following command:

```
sudo -H pip3 install --upgrade pip
```

### Step 4:
To install all the necessary Python packages for LightTwinSVM, run the following command:

```
pip3 install -r "requirements.txt" --user
```

### Step 5: (For Linux users only)
You need to check that **tkinter** module is available in your Python 3 distribution. Therefore, run the following command:

```
python3 -c 'import tkinter'
```

If an ImportError is shown, then you have to install tkinter package. Run the following command based on your Linux distribution:

Debian-based Linux distro:

```
sudo apt-get install python3-tk
```

RPM-based Linux distro:

```
sudo yum install python3-tkinter
```

### Step 6: (For Linux users only)
In order to compile C/C++ extension modules, you need to check that Python 3 header files and libraries are available on your Linux system. Hence run the following command:

```
python3-config --extension-suffix
```

The above command should return a ".cpython-*-linux-gnu.so" extension suffix. If not, you need to install Python 3 dev files. Run the following command based on your Linux distribution:

Debian-based Linux distro:

```
sudo apt-get install python3-dev
```

RPM-based Linux distro:

```
sudo yum install python3-devel
```

### Step 7: (For Linux users only)
LAPACK library is needed for compiling and linking the LightTwinSVM's C++ extension module. Therefore, you need to make sure that this library is installed on your system. Run the following command in the terminal to check the installation of LAPACK:

```
ldconfig -p | grep liblapack
```

The above command should return the path at which LAPACK is installed on your Linux system. Otherwise, you should install LAPACK library by running one of the following commands based on your Linux distribution:

Debian-based Linux distro:

```
sudo apt-get install liblapack-dev libblas-dev
```

RPM-based Linux distro:

```
sudo yum install lapack-devel blas-devel
```

### Step 8:
The LightTwinSVM's extension module depends on [Armadillo](http://arma.sourceforge.net/) which is a C++ linear algebra library. Therefore, you need to clone Armadillo's repository to have its header files for compilation. Again, make sure that your working directory in the terminal is "../LightTwinSVM". Now, run the following command to complete this step:

```
git clone https://github.com/mir-am/armadillo-code.git temp
```

### Step 9:
To install the optimizer package for LightTwinSVM, run one of the following commands based on your OS:

**Linux:**

```
g++ -O3 -Wall -shared -std=c++11 -fPIC `python3 -m pybind11 --includes` ./ltsvm/optimizer/pybind_clippdcd.cpp -o ./ltsvm/optimizer/clipdcd`python3-config --extension-suffix` -I ./temp/include -DARMA_DONT_USE_WRAPPER -lblas -llapack
```

**OSX:**

```
g++ -O3 -Wall -shared -std=c++11 -undefined dynamic_lookup `python3 -m pybind11 --includes` ./ltsvm/optimizer/pybind_clippdcd.cpp -o ./ltsvm/optimizer/clipdcd`python3-config --extension-suffix` -I ./temp/include -DARMA_DONT_USE_WRAPPER -framework Accelerate
```

After the compilation, you may check out whether the optimizer module exists in its own package by running the following command:

```
ls ./ltsvm/optimizer/ | grep "clipdcd$(python3-config --extension-suffix)"
```

### Step 10:
This is the last step for running the LightTwinSVM program. To complete the installation process, the "result" directory should be created for saving spreadsheets containing classification results:

```
mkdir "result"
```

To check that the program works properly, it is highly suggested to run unit tests by executing the following command (however, it is **optional** and takes several minutes.):

```
python3 -m unittest discover -s tests
```

When all the tests are finished, it is expected that the tests are passed with the "OK" message.

Finally, the LightTwinSVM program can be launched by running the following command in the terminal:

```
python3 -m ltsvm
```

Moreover, a **user guide** is provided [here](https://github.com/mir-am/LightTwinSVM#user-guide) to help users employ the program for solving their classfication problems.
 