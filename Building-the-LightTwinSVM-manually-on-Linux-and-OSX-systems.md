
I highly recommend "setup.sh" script for installing the LightTwinSVM program automatically. It does all the necessary steps for installing the program. However, for some reasons like failed installation using the setup script, you may need to follow installation steps to install the program manually.
In this page, a step-by-step guide is written for manual installation of the LightTwinSVM program on **Linux** and **OSX** systems.

### Step 1:
First of all, you need to make sure that Python 3.5 or newer is installed on your system. In order to do so, run the following command in the terminal:

``
python3 --version
``

If Python 3 is not present on your system, you should be able to find a guide on the internet which explains how to install Python 3 on a particular platform.

### Step 2:
Run the following command to clone LightTwinSVM repository to a directory of your interest:

``
git clone https://github.com/mir-am/LightTwinSVM.git && cd LightTwinSVM
``

Please keep in mind that for the rest of this guide, it is assumed that your working directory in the terminal is "../LightTwinSVM".

### Step 3:
As mentioned [here](https://github.com/mir-am/LightTwinSVM#dependencies), LightTwinSVM depends on several Python packages to work. Therefore, you need to make sure that the [pip tool](https://pypi.org/project/pip/) is installed on your system for installation required Python packages. Run the following command to check the installation of the pip tool on your system:

``
pip3 --version
``

If the pip tool is not available on your system, check out its official [documentation](https://pip.pypa.io/en/stable/installing/) for the installation procedure. Moreover, it is suggested to update the pip tool to the latest version by running the following command:

``
sudo -H pip3 install --upgrade pip
``

### Step 4:
To install all the necessary Python packages for LightTwinSVM, run the following command:

``
pip3 install -r "requirments.txt" --user
``

### Step 5: (For Linux users only)
You need to check that **tkinter** module is available in your Python 3 distribution. Therefore, run the following command:

``
python3 -c 'import tkinter'
``

If an ImportError is shown, then you have to install tkinter package. Run the following command based on your Linux distribution:

Debian-based Linux distro:

``
sudo apt-get install python3-tk
``

RPM-based Linux distro:

``
sudo yum install python3-tkinter
``

