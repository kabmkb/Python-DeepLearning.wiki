**Description:** This ICP is about embedded layers in detail. Sentiment analysis on the imdb dataset is done here.

**Objective:** The main objective is to learn how to use embedded layers understand it's function.

**Problem 1:** In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run 

Ans: 1. The no. of neurons in the output layer should be equal to the no. of equivalent unique values in the column label which is equal to 3.
2. We are given sigmoid as an activation function in the output layer instead we can use softmax because it is the best option for multi-class classification.
3. Input_dim is nothing but the size of the vocab which is 176488

We've to edit the value of neurons, activation function and add embedding layer where we'll have to prepare data for the vocab size to get the input dimension. 
Below are the screenshots explaining the sourcecode and the output:
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/1_1.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/1_2.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/1_3.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/OP_1.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/OP_1(1).png)


**Problem 2:** Add embedding layer to the model, did you experience any improvement?

Ans. The accuracy for the training data kept on increasing while the loss kept on decreasing.

![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/2%20(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/2%20(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/OP_2%20(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/OP_2%20(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/Figure_1.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/Figure_2.png)


**Problem 3:** Apply the code on 20_newsgroup data set we worked in the previous classes
from sklearn.datasets import fetch_20newsgroups
newsgroups_train = fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)

Ans: Used fetch_20newsgroups function which returns a list of raw text which is fed to feature extractor

![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/3%20(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/3%20(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_10/Screenshots/OP_3.png)

**Video link:** [Video: ICP_10](https://youtu.be/KceuSqNg2KY)

**Conclusion:** In this ICP I learnt about word embedding, embedding layer in keras, preparing data for embedding also used fetch_20newgroups function with the embedded layers.