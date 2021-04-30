**Description:** This ICP includes programs based on autoencoder and denoising autoencoder.

**Objective:** To study use of autoencoders for reducing the dimensions as well as adding noises to the existing data and calculate model loss and model accuracy.  

**Program 1:** Add one more hidden layer to autoencoder

Solution: Here, I've added a hidden layer which helps in decreasing losses from the given sourcecode. The losses decreases from 0.697 to 0.2856

![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/1%20(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/1%20(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/op_1.png)

**Program 2:** Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

Solution: Created an encoder and decoder model for the prediction on the test data and then plotted the images from the fashion_mnist data where we got an output from the decoder model which is compressed.

![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/2%20(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/2%20(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/2%20(3).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/op_2.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/op_2_Figure.png)


**Program 3:** Repeat the question 2 on the denoising autoencoder

Solution: We are adding a hidden layer to the denoising source code and then created and encoder and decoder model for the prediction and plotted reconstructed denoised images.

![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/3%20(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/3%20(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/3%20(3).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/op_3.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/op_3_Figure_1.png)

**Program 4:** plot loss and accuracy using the history object

Solution: Plots for the model accuracy and model loss for the first 10 epochs.

![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/4(1).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/4(2).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/4(3).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/4(4).png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/op_4.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/op_4_Figure_2.png)
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP_13/Screenshots/op_4_Figure_3.png)


**Video:** [Video: ICP_13](https://youtu.be/OUiJ-Yd8mag)

**Conclusion:** In this ICP I learnt about use of autoencoders for reducing the dimensions and denoising autoencoders, plotted the data, and model loss & accuracy. 