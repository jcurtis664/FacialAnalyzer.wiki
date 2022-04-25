In order to generate clusters of similarly structured faces, you must use the Python file 'match_faces.py' located in the main folder.

## Assumptions
* Downloaded the necessary files: match_faces.py, database.csv, ScanInfo folder
* Each patient in the ScanInfo folder has a jpg file with the same naming convention (patient_name.jpg)
* New path location variable in match_faces.py has been changed to reflect your file structure

***
Once these assumptions have been met, generating the clusters is as simple as running the code.

***
The code will create 6 clusters with a varying number of centroids based on the 6 algorithms used, which are:
1. Kmeans
2. Affinity Propagation
3. BIRCH
4. Agglomerative
5. Spectral
6. Gaussian Mixture Model

***
These clusters will be saved in the 'new path location' in separate folders with the naming convention 'face_group_[CLUSTERING ALGORITHM]', for example: 'face_group_affinity'.

In each of these cluster folders, there will be 'x' number of group folders with the naming convention 'face_groupX', which contain the jpgs of each patient in the cluster.

![image](https://user-images.githubusercontent.com/71359540/165177937-b1986bd5-a682-4ddf-a081-4440dd4fdf6f.png)


***

In addition to generating the clusters, match_faces.py will generate a graph comparing the sum of the average distances from each patient's ratios to the centroid of the cluster in order to compare which clustering algorithm generates the most accurate clusters.

![image](https://user-images.githubusercontent.com/71359540/165178495-c73dbbd2-6262-44ad-9b9c-f3d45ba0d7dc.png)
