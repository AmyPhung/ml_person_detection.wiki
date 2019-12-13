### Previous: [[PCL Segmentation]]
***

# Cluster Features
In order to train a classifier to distinguish between point clusters, the team chose to define a set of features to extract from each cluster and feed to the classifier. This approach to using lidar data with machine learning techniques is fairly standard, but the feature sets used by different classifier implementations differ greatly. Below are the feature sets explored by the team.

## Feature Set 1: Volume, Density, Eigenvalues
The first feature set that the team chose to use came from a 2018 paper titled "[Classifying 3D objects in LiDAR point clouds with a back‑propagation neural network](https://link.springer.com/content/pdf/10.1186%2Fs13673-018-0152-7.pdf)". The researchers in the paper defined their feature set as the following:
- Cluster bounding box volume
- Custer density (points per bounding box volume)
- Eigenvalues of three principal component vectors

__Volume__, in theory, is useful in distinguishing large objects from small objects. However, it becomes misleading when a section of an object is scanned. Additionally, scanning a car from the side vs from a forward angle provides point clouds with significantly different volumes, as shown in Fig. 1.

 [[191212_ml_car-scan-side.png]] | [[191212_ml_car-scan-front.png]]
:-------------------------------:|:--------------------------------:
Figure 1a: Car scanned from side | Figure 1b: Car scanned from front

__Density__ is helpful in solving the first problem with volume, namely distinguishing between well-scanned objects and poorly scanned objects. This metric is robust enough that the team has explored using it as a filtering step, removing objects below a certain density as inclassifiable. As seen in Fig. 2a, vehicles that are further away from the scanner are much less dense and, therefore, difficult to make out. 

[[191212_ml_car-scan-sparse.png]]  | [[191212_ml_car-scan-dense.png]]
:---------------------------------:|:------------------------------ :
Figure 2a: Sparse car at distance  | Figure 2b: Dense car up close

Thresholding valid objects by density could run into issues with large objects, however. Signs and pedestrians may have a high density due to their size, while cars may have a low density overall despite a high density on their surface.

- Why they might help
  - represent distribution along axis
  - cars have a distinct x-y distribution along their axis
[[191212_ml_feature-eigen-car.png]]
  - people are pretty much posts
[[191212_ml_feature-eigen-person.png]]

## Spatial Features
- Define spatial features
[[191212_ml_feature-car_near.png]]  [[191212_ml_car_far.png]]
  - count
  - volume
  - density
  - distance
  - cite paper
- Why they might help
  - sort clusters by significance
  - 
## Intensity Features
- Define intensity features
- Why they might help
  - cars are shiny, signs are really shiny, people aren't shiny
  - cite paper

## Future Work
- Talk about other features in velodyne dataset, why they may work for signs

# Sources

***
# Next: [[Data Visualization]]