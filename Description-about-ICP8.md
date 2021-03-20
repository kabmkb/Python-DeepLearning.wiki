**Description:** This ICP is about deep learning on keras library. It uses diabetes and breast cancer case files. 

**Objective:** Main objective of this ICP is to study deep learning on Keras and form dense layers to the codes and checking the accuracy changes we also imported standardscalar function from the sklearn library to check the accuracy.

**Program 1, 2 and 3:**
1.	Use the use case in the class:
a.	Add more Dense layers to the existing code and check how the accuracy changes.

2.	Change the data source to Breast Cancer dataset * available in the source folder and make required changes

3.	Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).
from sklearn.preprocessing import StandardScaler

sc = StandardScaler()

**Solution:** We used keras, sklearn, pandas and numpy libraries. We read the diabetes.csv file, splitted the data into training and testing. Then we created a sequential model added dense layers and then we compiled and evaluated the model by checking it's accuracy. We applied the same process for the breast cancer dataset and checked the accuracy. We normalized the dataset before feeding the data to the model and checked how that changes the accuracy.
 
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP8/Screenshots/ICP8.png)

**Video link**[Video: ICP8](https://youtu.be/u7NU1MzSkPI)

**Conclusion:** Learnt about deep learning on keras library, how to create layers with dense function to check the accuracy of the model.