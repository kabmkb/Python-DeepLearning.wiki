[Video: ICP6](https://youtu.be/piBx-e91cac)**Description:** This ICP6 is based on clustering (KMean evaluation), silhouette score for the clustering, feature scaling for removing redundant and irrelevant features and dimension reduction techniques like principal component analysis.

**Objective:** To learn concept of clustering and study Kmean in detail, also use of dimension reduction techniques like principal component analysis. 

**Program 1:**
Apply K means clustering in the data set provided below:
https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy  (You can find data description in this link https://umkc.box.com/s/okcxw829g3m5efkljbtwpoft23bmvvnw )
•	Remove any null values by the mean.
•	Use the elbow method to find a good number of clusters with the KMeans algorithm
•	Calculate the silhouette score for the above clustering

**Ans:** Initially we found out all the null values and replaced it with the mean values of the respective column and then built Kmean model and plotted the graph using elbow method of no. of clusters vs error.
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP6/Screenshots/Output.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP6/Screenshots/Output_1.png)

**Program 2:**
Try feature scaling and then apply KMeans on the scaled features. Did that improve the Silhouette score? If Yes, can you justify why
**Ans:**
Here we used feature scaling technique and evaluated model using silhouette score which is better than program 1 as it is closer to the decision boundary.
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP6/Screenshots/Output_2.png)

**Program 3:**
Apply PCA on the same dataset. Apply kMeans algorithm on the PCA result and report your observation if the silhouette score improved or not?
**Ans:**
PCA gives output of silhouette coefficient as 0.39379
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP6/Screenshots/Output_2.png)

**Program 4:**
Visualize the clustering of first bonus question
**Ans:**
![]( https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP6/Screenshots/Output_3.png)

Video_ICP6[Video: ICP6](https://youtu.be/piBx-e91cac)

**Conclusion:** From this ICP6 I learnt how to build K means model, evaluate using silhouette score, learnt use of new function viz., preprocessing from sklearn library, feature scaling and selection and dimension reduction technique named PCA.  
