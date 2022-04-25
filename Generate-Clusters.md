In order to generate clusters of similarly structured faces, you must use the Python file 'match_faces.py' located in the main folder.

## Assumptions
* Downloaded the necessary files: match_faces.py, database.csv, ScanInfo folder
* Each patient in the ScanInfo folder has a jpg file with the same naming convention (patient_name.jpeg)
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