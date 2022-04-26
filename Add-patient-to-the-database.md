In order to add a new patient to the database (database.csv), you must use the Python file named "read_in.py" located in the main folder.

***

## Assumptions
* Downloaded the necessary files: read_in.py, database.csv
* Folder location variable in read_in.py has been changed to reflect your file structure
* Patient's JSON file has been properly generated from digitized-rhinoplasty.com [see [How to enter faces into the digitized rhinoplasty website](https://github.com/jcurtis664/FacialAnalyzer/wiki/How-to-Generate-Facial-Landmarks-(Digitized-Rhinoplasty-Website))]
* Patient's JSON file has been properly saved in the chosen folder location

***

Once these assumptions have been met, adding the patient into the database is 1 or 2 simple lines of code.

***
## Generate Ratios
Firstly, you must generate the 5 key ratios using the function 'create_ratios()' which takes your patient name as the parameter [i.e. create_ratios('JaredC')]
These 5 ratios use the landmarks from the JSON file and are as follows:
1. Distance between outer edges of patient's eyes / Distance between outer corners of patient's lips
2. Distance between outer corners of patient's lips / Distance between inner edges of patient's eyes
3. Distance between top of forehead and bottom of forehead / Distance between middle of lips and bottom of chin
4. Distance between bottom of forehead and top of nose / Distance between bottom of nose and middle of lips
5. Distance between top of forehead and bottom of chin / Distance between two cheekbones

***

## Add Ratios to Database
Second and finally, you must add these ratios to the existing database.csv file. This is accomplished by using the function 'add_new_patient()' which takes the newly generated ratios as the parameter [i.e. add_new_patient(ratios)]

Adding a new patient should accordingly look something like this:

![image](https://user-images.githubusercontent.com/71359540/165140183-be75b3c0-4589-456e-83e6-e1180285fd47.png)
