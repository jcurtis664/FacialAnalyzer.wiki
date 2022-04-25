# Welcome to the FacialAnalyzer wiki!

***

## Subsystems
There are a few distinct subsystems that are necessary to the functionality of the FacialAnalyzer system:
1. [How to use FaceGen](https://github.com/jcurtis664/FacialAnalyzer/wiki/How-to-use-FaceGen)
2. [How to Generate Facial Landmarks](https://github.com/jcurtis664/FacialAnalyzer/wiki/How-to-Generate-Facial-Landmarks-(digitized-rhinoplasty-website))
3. [Adding Patients to the Database](https://github.com/jcurtis664/FacialAnalyzer/wiki/Add-patient-to-the-database)
4. [Generating Facial Clusters](https://github.com/jcurtis664/FacialAnalyzer/wiki/Generate-Clusters)
5. [Modeling in Blender](https://github.com/jcurtis664/FacialAnalyzer/wiki/How-to-use-Blender)

***

## General Setup
In order to operate the system, there is some necessary setup that must first be completed.

***

### Installing Python
First and foremost, Python v3.0 or later needs to be installed on your machine to run the majority of the code.

The newest version of Python can be installed [here](https://www.python.org/downloads/).

Simply click the 'Download Python' button to download the 64-bit installer. Then, open the installer and follow the instructions.

![image](https://user-images.githubusercontent.com/71359540/165189921-51c6e299-e105-4b73-9e44-86dac826f242.png)

*For a more in-depth tutorial check out [this video](https://www.youtube.com/watch?v=dX2-V2BocqQ&ab_channel=ProgrammingKnowledge).*

***

### Installing Python Packages
Much of the code relies on existing Python packages.

In order to install these packages, you must use the command '$pip install [package_name]'. This can be done in the command prompt/terminal like this, where 'numpy' is the Python package you wish to install:

![image](https://user-images.githubusercontent.com/71359540/165190356-d9d897dd-d838-42b8-a18a-9e0d011ad491.png)

The necessary Python packages are as follows:
* numpy
* openpyxl
* pandas
* matplotlib
* sklearn

*For a more in-depth tutorial check out [this website](https://packaging.python.org/en/latest/tutorials/installing-packages/).*