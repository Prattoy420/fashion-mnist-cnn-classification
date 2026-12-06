# fashion-mnist-cnn-classification
# Project Overview: This Project is mainly Classify the 10 category in Fashion Mnist dataset.In this model Architecture I used CNN Basics,Pytorch,Numpy,Matplotlib,Scikit-learn,Python Oviously this the main library or Technologies.
# techniques:
Data Loading ,Basis Data Preprocessing,EDA,Scaling,Train-test-split,Used Dataset and DataLoader Class,The whole model shifted in GPU because of training fast and optimize computation.
# CNN
CNN Architecture
1)Convolution,2)Pooling,3)Padding,4)Stride,5)Flatten,6)Convert into Tensor
# ANN
1)Flatten to Fully Connected layer ,2)Hidden layers with some neurons,3)Use Activation Function like relu,3)Use BatchNormalization,4)Dropout,5)Use Softmax for Classify Catagory classes.
# MODEL TRAIN
## Forward and Backward Propagation
predict the output using forward propagation and calculate the gradient of model parameters(weight and bias) and update it using gradient descent .the Whole workflow using Torch.optim.SGD.Calculate loss and minimize it .
## Evaluation
Evaluate the train model by test or validation dataset.The at last calculate the overall accuracy of the model and compare with train accuracy.Find out that model is overfitting or not

This is the full overflow of this CNN Architecture.
