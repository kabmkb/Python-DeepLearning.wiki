
**Description:** Usage of different types of libraries like pandas and sklearn for writing the programs. Also, using different types of machine learning classification algorithms for finding the accuracy of the model.

**Objective:** Using scikit and pandas library, also Naive Bayes and SVM classification algorithm and finding relation between features and target. As well as finding the accuracies of both the models and finding out which one is better.

**Program 1:**
Find the correlation between ‘survived’ (target column) and ‘sex’ column for the Titanic use case in class.
Do you think we should keep this feature?
Observations: 
1. Female survival rate is 74.203%
2. Male survival rate is less than female which is 18.89%
This gives tells us that we should keep the sex column feature in the case.
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP4/Screenshots/Program%201.png)


**Program 2:**
Implement Naïve Bayes method using scikit-learn library
Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd 
Use train_test_split to create training and testing part
Evaluate the model on test part using score and 
classification_report(y_true, y_pred)

First, we import pandas libraries, to split,the data , from sklearn library we are using certain functions like metrics, classification_report, GaussianNB, train_test_split. With the help of these functions first we are spliting the data into training and testing then we are using GaussianNB classifier for calculating the accuracy of the model. 

https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP4/Screenshots/Program2(1).png
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP4/Screenshots/Program2(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP4/Screenshots/Program2(3).png)


**Program 3:**
Implement linear SVM method using scikit library
Use the same dataset above
Use train_test_split to create training and testing part
Evaluate the model on test part using score and 
classification_report(y_true, y_pred)
Which algorithm you got better accuracy? Can you justify why?

Ans: This is similar to the program 2, but here we've used Support Vector Machine's classifier for finding the accuracy of the model. We've used the same libraries like program 2 but one new function called SVC is used. This model gives higher accuracy than the Naive Bayes classifier. The output is shown.
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP4/Screenshots/Program3(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP4/Screenshots/Program3(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP4/Screenshots/Program3(3).png)

[Video: ICP4]((https://youtu.be/5cOSwU7D3O8))
Conclusion: I've learnt functions from the different libraries like scikit and pandas. Learnt different types of machine learning's classification algorithms. Also learnt how to read the CSV file, split the data, and use of different functions like GaussianNB and SVC for finding the accuracy of the model and also the comparison of which model is better.