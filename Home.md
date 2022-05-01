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

***
### Installing Blender
Blender is a free and popular 3D modeling software and is necessary for generating and editing 3D models of patients' faces.

This system uses Blender v2.90 or later and it can be downloaded from [here](https://www.blender.org/download/).

Simply click the 'Download Blender' button to download the 64-bit installer. Then, open the installer and follow the instructions.

![image](https://user-images.githubusercontent.com/71359540/165191472-307254b5-5cd7-4489-a01c-e5b06e6403a7.png)

*For a more in-depth tutorial check out [this video](https://www.youtube.com/watch?v=kfh3NlYEDDM&ab_channel=DCPWebDesigners).*

***
### Installing Python Packages in Blender
Blender is a standalone program, however, you can create and run Python scripts within the application.

For our system, you will need to install the Python package 'openpyxl' into the Blender modules folder.

There are a number of ways this can be done, but the easiest method is by simply pip installing openpyxl through the command prompt and copying the package into the Blender modules folder.

Once openpyxl has been pip installed [see Installing Python Packages above], you can find it in your site-packages folder (c:\users\user\appdata\local\programs\python\python310-32\lib\site-packages).

![image](https://user-images.githubusercontent.com/71359540/165192154-793ad5b8-03d5-47e6-aa56-76e27c77bd98.png)

Then, simply copy the 'openpyxl' folder and the 'openpyxl.dist-info' folder into the Blender modules folder, which can be found in 'C:\Program Files\Blender Foundation\Blender 2.90\2.90\scripts\modules'

*For a more in-depth tutorial check out [this website](http://www.codeplastic.com/2019/03/12/how-to-install-python-modules-in-blender/).*

***
### Installing FaceGen
FaceGen Modeller is a free 3D modeling software and is necessary for generating and manipulating 3D faces and head meshes for the database.

FaceGen Modeller Demo can be downloaded [here](https://facegen.com/modeller_demo.htm).

Simply click the 'fgModeller331Demo64.msi' button to download the 64-bit installer. Then, open the installer and follow the instructions.

![FaceGenModellerDownload](https://user-images.githubusercontent.com/90427474/166132006-e15f9444-9b7a-4d25-ae96-6d3127ddfe99.png)