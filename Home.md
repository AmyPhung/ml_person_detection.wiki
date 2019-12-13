[[191212_ml_poster-v2.pdf]]

# Project team: Amy Phung & Connor Novak

In this project, we attempted to use machine learning to detect and classify different objects in a 3D pointcloud using the labeled datasets from Waymo. Our process and observations are outlined in this wiki, and we recommend navigating this wiki by going through the pages in this order:
+ Home
+ Data Sources
+ PCL Segmentation
+ PCL Feature Representation
+ Model Development

On each page, the next page should be linked at the bottom.

# Sources:
### Articles
0. Medium: “3D Object Detection from Lidar Data with Machine Learning”
1. Histogram-based thresholding: https://hcis-journal.springeropen.com/articles/10.1186/s13673-017-0120-7
2. Clustering with an unknown number of clusters: https://stackoverflow.com/questions/10136470/unsupervised-clustering-with-unknown-number-of-clusters
### Papers
1. “Classifying 3D objects in LiDAR point clouds with a back-propagation neural network” https://link.springer.com/content/pdf/10.1186%2Fs13673-018-0152-7.pdf
[?] ResearchGate: A Comparative Study of Machine Learning Regression Models on Lidar Data
A comparison of various machine learning techniques for 
    [?] USC.edu Aerial LiDAR Data Classification using Support Vector Machines (SVM)
[?] LIDAR-based 3D Object Perception https://velodynelidar.com/lidar/hdlpressroom/pdf/Articles/LIDAR-based%203D%20Object%20Perception.pdf
Object Detection
Occupancy grid
Label each cell as a binary occupied or not occupied based on number of points
Object = connected component (group of connected occupied cells)
x ,y axis of box = orthonormal eigenvectors of covariance matrix of points in object
Edges of box are drawn so that all points are contained
Classification
For objects close to sensor, point density is very high - uniform down-sample points for object until only 200 pts are left - features are computed only using these 200 pts
Object level features:
Maximum object intensity
Mean object intensity
Object intensity variance
Object volume (based on bounding box)
Histograms of point level features
Lalonde Features (scatter-ness, linear-mess, surface-ness)
Anguelov features (?)
Use these features in a SVM classifier
Tools
[?] Scikitlearn: “Choosing the Right Estimator” Map
[?] Waymo: Open Dataset
[?] Scikitlearn: Different clustering algorithms https://scikit-learn.org/stable/modules/clustering.html

link papers here + why we used them
back propogation paper - good starting point for features to use,straightforward dataset filtering
velodyne paper - good additional features, SVM
waymo data

***
### Next Page: [[Data Sources]]