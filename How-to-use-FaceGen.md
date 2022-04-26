In order to make more faces for your database, we used an application called FaceGen. It was the only free software we could locate that could input 2D images and output them as 3D images with sufficient quality as well as with the data types that were required (JPEG, OBJ, & MTL).

# Installing FaceGen
https://facegen.com/modeller.htm

This is the link to download the software and again we used the free version which has no hair included and has a big FG in blue printed on the forehead.
For the extent of the project, this is not an issue, since we're only focusing on the nose.
![image](https://user-images.githubusercontent.com/47124039/164075734-b6d0f787-76c8-4ee0-ac2a-472e78e4a694.png)

An example of what I was referring to previously



![image](https://user-images.githubusercontent.com/47124039/164076461-85afba03-2c79-4b10-a778-dd0e1e33ab98.png)

# Application Setup
Once you download FaceGen you will be greeted with this start menu. However, you will need to go to the "File" tab on the top right of the screen. Once you click that, the 3 subtabs underneath the original 8 tabs will change. Click on the "Export" tab. You should see these options on the right side.


![image](https://user-images.githubusercontent.com/47124039/164077317-d7bb6b79-f1ce-4a93-a71a-d6015c067726.png)


Select the same options I have here. This ensures the application outputs the 3D images in the necessary files as mentioned before (JPEG, MTL, & OBJ).  For the Expression section, we kept it to "current expression", we did not test what neutral expression did to the images. The Similarity transform section does not need to be changed or touched.

# Creating a 3D Face
Once you have completed that, you're now ready to scan in 2D images to make a 3D face. To do this, return to the "Create" tab that you previously started on. Once again the tabs are on the top right of the screen. 

You'll need to upload 3 separate images to generate a 3D face. One from the front, and both sides of the face. The application provides examples of good images vs bad ones. This is very important for the 3D generation so try to find clear pictures where the person is looking directly into the camera while making little to no facial expressions. PNG and JPG images are usable. We recommend looking up front and side profile images on whichever preferred search engine you use. These images typically don't have the person making any facial expression. These images, however usually only have a front and one side picture put together in one image. Simply crop the image to get the 2 separate pictures and for the side profile, flip the image and save it as the other side. You should now have 3 images.

Once your images are uploaded, click on the next button underneath. This will take you to the landmark stage. The application walks you through this stage. All that is required is that you click where the application is telling you where to click. This will create a green plus sign where you clicked and the application will require you to repeat this step until all of the necessary landmarks are placed. You will then have to repeat this step for the left and right side of the face.

Once you complete placing all the landmarks for each side, this screen will pop up.

![image](https://user-images.githubusercontent.com/47124039/165213165-a68af6b5-01c0-43ed-8d66-4162c863d431.png)


Leave both options blank and click "Create from photo(s)" The application will analyze the image and this will take somewhere between 15-40 seconds and your facial image should generate successfully.

You've now created a 3D facial image from several 2D images.

# Modifying your 3d Facial Image
Once you have completed generating a 3D facial image you should export that facial image. View the exporting section below for more information. Once you've exported it keep that 3D face and modify it to create multiple faces from the original 3D images.

In order to modify your 3D face after you've exported it, you need to navigate to the "Modify" tab on the top right. Once you do you will be greeted with these options.

![image](https://user-images.githubusercontent.com/47124039/165213378-560e7903-25b3-4fca-b051-08ccf97776f3.png)


As you can see this will allow you to change the Age, Gender, Caricature, symmetry, and ethnicity of your face. All you need to do is move a slider from one direction to the other and you will see the change in real-time. 

It is recommended that you use 1 slider at a time and use your judgment to decide if the new face you've created is sufficiently different enough from what you started with. 1 slider at a time should be enough but feel free to change multiple at a time. 

Once you've created a sufficiently different face go back to the export tab and export that face. Return to the modify tab and continue modifying the face to get more alternate faces. You should be able to create 6-10 different faces from the original 3 2D images you started with. Here is an example of what setting the Age slider to the max-age does to the previous face shown (and this would be considered sufficient enough to export as another face).

![image](https://user-images.githubusercontent.com/47124039/165213487-543c6dc4-a0c3-42d4-8a66-b10a5fb31ea2.png)


# Exporting your 3D Face
If you followed the steps in the Application setup correctly all you need to do is navigate to the "File" tab. Click on it and at the very bottom is the "Export" button.

Click on this button and the file directory will pop up allowing you to name the file and choose where to export it to. Highly recommend creating a separate folder to store all your face data because exporting 1 face should create 3 different files(JPG, MTL, OBJ) if you've set it up correctly. It is also highly recommended that you put the 3 different file types into 1 folder representing 1 one face so you don't have to go looking for each different file for one face in the future. Here is an example of what I'm referring to.

![image](https://user-images.githubusercontent.com/47124039/165213695-762ac1d0-7cc4-423c-ac3c-1e90116c96d3.png)


and each folder should look like this inside for you

![image](https://user-images.githubusercontent.com/47124039/165213872-4c05f7c1-7cb7-443c-8d0b-90cbdca4845f.png)


You should have everything you need to know about FaceGen. Good Luck!