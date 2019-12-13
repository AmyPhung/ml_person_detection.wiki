# Previous: [[PCL Feature Representation]]
***
Once a feature set has been defined that can differentiate between the classes, the last step of the process is to create and train a classifier that can classify clusters based on those features. Much of the body of machine learning work done on lidar data has been done using pattern analysis algorithms, of which a well-known example is a Support Vector Machine. Support Vector Machines attempt to differentiate between classes of data by generating hyperplanes that separate clusters of the data in the n-dimensional feature-space. The form these hyperplanes take is dependent on the kernel, and can be linear, radial, polynomial, or more exotic. 

The team's dataset exhibited significant non-linearities around certain pairs of parameters. Linear regression performed quite poorly in this case, averaging a correct guess on 30-40% of the test dataset, as compared to the 25% correct guess rate of random chance.

In order to account for the non-linearity, the team applied a SVM with a radial-based function kernel. This kernel allows for non-linear fitting to the data, at the cost of a risk of overfitting if the model parameters are tuned incorrectly. 

In order to better understand the relationship between features, the team did some explorations of subsets of the data, sub-selecting features and classes to compare.

# Experiment 1
The first experiment created was a basic linear regression model trained on density and volume, with a subselected dataset of cars and pedestrians. The resulting model and confusion matrix is shown in Figure 1. This experiment was run to show that cars and people are very different in terms of density and volume - cars are big and sparse, while people are small and dense.  
__Classes:__ Cars, Pedestrians  
__Features:__ Density, Volume  
__Accuracy:__ 96.5%

 [[191212_ml_linear-density-vol_1-2_graph.png]] | [[191212_ml_linear-density-vol_1-2_confusion.png]]
:-------------------------------:|:--------------------------------:
Figure 1a: Linear SVM predicting car vs person | Figure 1b: Covariance matrix of Fig. 1a SVM

As shown by the figure above, the proposed relationship across density and volume between cars and pedestrians holds out for the most part, although there are some pedestrians with surprisingly high volume. This may be due to the pedestrians walking on the sidewalk, which in some frames was tall enough not to get selected by the ground plane cutoff. As such, the sidewalk beneath the pedestrian would also be selected, increasing the overall volume.

# Experiment 2
The second experiment 
 [[191212_ml_linear-density-vol_1-3_graph.png]] | [[191212_ml_linear-density-vol_1-3_confusion.png]]
:-------------------------------:|:--------------------------------:
Figure 1a: Linear SVM predicting car vs sign | Figure 1b: Covariance matrix of Fig. 1a SVM