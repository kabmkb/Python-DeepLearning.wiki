**Description:** This ICP is about image classification with CNN, first we are going to train the model and then evaluate it.
**Objective:** To understand the concept CNN and use it for improving the accuracy of the model.

**Problem 1:** Follow the instruction below and then report how the performance changed.(apply all at once)
•	Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Flatten layer.
•	Dropout layer at 20%.
•	Fully connected layer with 1024 units and a rectifier activation function.
•	Dropout layer at 20%.
•	Fully connected layer with 512 units and a rectifier activation function.
•	Dropout layer at 20%.
•	Fully connected output layer with 10 units and a Softmax activation function

Did the performance change?
**Ans:** Yes, the performance improved and the accuracy of the model is 41.62%. Below are the screenshots explaining the details of the sourcecode and the output. Here I've used 2 epochs.
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_11/Screenshots/1(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_11/Screenshots/1(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_11/Screenshots/1(3).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_11/Screenshots/op_1(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_11/Screenshots/op_1(2).png)


**Problem 2:** 2. Predict the first 4 images of the test data using the above model. Then, compare with the actual label for those 4 images to check whether or not the model has predicted correctly.


**Problem 3:** Visualize Loss and Accuracy using the history object


**Video Link:**

**Conclusion:**