***IMPORTANT DISCLAIMER***

The Blender file/scripts will need to be edited to accommodate the change in the number of facial landmarks!

It is currently built for 48 landmarks. However, we have since opted to use fewer landmarks [see [Enter faces into digitized-rhinoplasty](https://github.com/jcurtis664/FacialAnalyzer/wiki/How-to-enter-faces-into-the-digitized-rhinoplasty-website)]

***

In order to generate an editable 3D model of a patient, the popular software 'Blender' must be used. More specifically, the Blender file 'NovaIntia2.blend'.

***

## Assumptions
* Blender v2.90 or later is installed
* openpyxl is installed in Blender modules (C:\Program Files\Blender Foundation\Blender 2.90\2.90\scripts\modules) [see [General setup](https://github.com/jcurtis664/FacialAnalyzer/wiki)]
* Access the necessary files:
    * NovaIntia2.blend
    * Patient's original facial landmarks (PATIENT_NAME_df.xlsx) generated from read_in.py [see [Add patient to the database](https://github.com/jcurtis664/FacialAnalyzer/wiki/Add-patient-to-the-database)]
    * Patient's edited facial landmarks (PATIENT_NAME.xlsx) generated from generate_new_points.py (*needs to be rewritten)
    * Patient's ScanInfo folder (.obj, .mtl, .jpg)

***
Once these assumptions have been met, simply open the file 'NovaIntia2.blend' to begin modeling.

***
## Generating GUI
In order to select the files you need to generate the 3D model, you must run the script 'NovaInitiav2.py' inside of Blender.

This is done by clicking this drop-down menu and selecting the correct file (NovaInitiav2):

![image](https://user-images.githubusercontent.com/71359540/165183542-cc1d8c3f-d618-4517-a310-4a3bfa6721d2.png)

Once you've opened this file, simply click the run button, which should create a new tab to the left.

![image](https://user-images.githubusercontent.com/71359540/165183868-80117a6c-a425-44be-9cc4-f52c39e1c0dd.png)

Clicking this tab will reveal the GUI interface for selecting the patient's files.

![image](https://user-images.githubusercontent.com/71359540/165183923-2a8ac4eb-547c-482b-933f-e8385356dd51.png)

***

## Displaying the Model
To actually display the 3D model, simply click each text box and choose the file path to the necessary file.
* dataPointsFile_path --> Patient's original landmarks
* newDataPointsFile_path --> Patient's edited landmarks
* faceObjectFile_path --> Patient's .obj file
* meshFile_path --> Patient's ScanInfo folder

Then, click the first four buttons from left to right to set each file path respectively.

Once everything has been set up properly, click the 'add points' button on the far right of the panel in order to generate the 3D model.

You can then use 'Sculpt Mode' in Blender to stretch and warp the patient's nose to the desired proportions.

***

***IMPORTANT DISCLAIMER***

In order for the 3D model to be properly textured, the patient's .mtl file (located in their ScanInfo folder) will likely need to be edited in order to point to the correct jpg file!

By default, it will point to a file named 'head3d.jpg'. If this is the case, it will look something like this:

![image](https://user-images.githubusercontent.com/71359540/165186115-71d1ea9e-7833-4f85-b325-4b5857b2f78d.png)

In order to fix this, change the parameter named 'map_Kd' to the appropriate file name.

For Example:

![image](https://user-images.githubusercontent.com/71359540/165185367-d074ad65-68ec-4f3e-9334-edc44910cd45.png)

Should be changed to:

![image](https://user-images.githubusercontent.com/71359540/165185489-fdc65b07-7796-488f-a316-1d19c392682b.png)

