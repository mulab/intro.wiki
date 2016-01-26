# Tutorial
Machine Learning Course by Andrew Ng in Coursera (https://www.coursera.org/learn/machine-learning) is a good start for those who is a freshman to machine learning. You should go over those videos and lecture notes to have a basic understanding of machine learning methodology. The exercise is also valuable.

[UFLDL Tutorial](http://deeplearning.stanford.edu/tutorial/) is also provided by Andrew Ng in Stanford University, which material is more deep than Coursera.

# Homework
Homework below all deal with MNIST handwriting digits classification problem (http://yann.lecun.com/exdb/mnist/).
We will use several method with increasing difficulties and capabilities to solve this problem.

This challenge is also available in kaggle (https://www.kaggle.com/c/digit-recognizer). You are encouraged to compete at kaggle to see if you can get a high rank :)

## Level 0
As a start and warm up practice. If you feel it too simple for you, just skip and head forward level 1.

### Problem Specification
Using logistic regression to solve MNIST classification problem. You may use one-vs-all method to convert 2-class problem by original logistic regression to 10-class. You may regard it as a single layer neural network.

Background knowledge for this task can be found in week 3 of [Coursera Machine Learning Course](https://www.coursera.org/learn/machine-learning), which contains logistic regression and one-vs-all method.

You may use any language you like, but the core algorithm need to be implemented by yourself. Which means framework like Caffe and Theano are forbidden.

Since it is a simple task with simple algorithms, to implement the core algorithm, all you need to do is just write a matrix multiplication. This can be done easily using MATLAB or Python(with the help of numpy). You can also use the framework provided by Andrew Ng's course, which may be easier for you to get started(but some modification is needed such as dataset loading).

You must use a full MNIST dataset rather than Ng's reduced version.

### Submission Requirements
Please submit you code along with your report which contains simple illustration of you code and analysis of your result. Email to hqythu@gmail.com. Your submission should not contain dataset file or saved model(which is toooooo large).

### Other Notes
For your convenience, I upload the .mat file for the full MNIST dataset (http://pan.baidu.com/s/1o7gj89s). The full dataset contains 60000 training images and 10000 test images. Each image is 28*28 and is represented as a vector of 784 numbers, and each image is assigned a label range from 1 to 10 to represent the corresponding number(this is for subscript convention for MATLAB, since MATLAB array subscript start from 1. So we made label 0 to be 10). Images is normalized to 0~1(which origin should be gray-scale of 0~255).

The mat file contains four matrix: train_x, train_y, test_x, test_y. Each image is a column in this matrix, so train_x is a 784*60000 matrix.

You can only use training data to train your model.

If properly implemented, you are expected to get a test accuracy of about 90%.

### Deadline
2016.01.24. If it is easy for you, quickly finish this and head for level 1.


## Level 1
Building a multi-layer neural network for the same MNIST classification task. This correspond to week 4 and 5 of Coursera by Andrew Ng. You can also have a glance at http://ufldl.stanford.edu/tutorial/supervised/MultiLayerNeuralNetworks/ for more detailed knowledge.

You are going to implement the forward and backward propagation algorithm for training. Backpropagation for gradients calculation turns out to be the most important and subtle point of neural network. Please spend enough time and work to figure it out.

In this homework, use euclidean loss (i.e. square of difference between outcomes and labels) as the cost function and do gradient descend. Use the same technique as before, let your network output 10 numbers which represent the probabilities(let just think as it) of each category, and thus the one with largest value should be the final prediction. The label is constructed use one-vs-all skill, which means each label is a vector of 10 elements, with the position of the actual label be 1 and the other to be 0.

The activation function right after each layer have several kinds, each has different impact on performance of the network. The most common is, sigmoid, ReLU(rectified linear), hyperbolic tangent. Be sure to learn them well before start your coding (use Google or just view http://ufldl.stanford.edu/tutorial/supervised/MultiLayerNeuralNetworks/)

### Problem Specification
Use *Euclidean Loss* for the whole homework. Use the same dataset file as level 0. Plot the value of loss function and accuracy to every epoch during training (both on training and test dataset).

1. Construct a neural network with one hidden layer, and compare the difference of using different activation function (at least you should compare sigmoid and ReLU). You can discuss the difference in training time, convergence, and accuracy. Simply analyse the result.

2. Construct a neural network with two hidden layer, and do the task above. Compare the difference of one and two hidden layer and do the analysis.

3. If you have more time, try add more layers to do some experiments and analyse the result.

Discussion: 
1. How will the standard deviation of the initial weight influence your result? And discuss why.
2. Why ReLU seems to be faster in terms of convergence?

### Submission Requirements
The same as before.

### Other Notes
I upload the MATLAB framework for this homework in my neural network course to http://pan.baidu.com/s/1o7gj89s (HW1.rar). The code is well modularized and you only need to implement forward and backprop algorithm for some required layers. If you use python, you may also benefit from the code organization and use in your code. Even though you have the resources, I strongly recommend you to implement your framework yourself and use this as a reference, since is contains some more advanced topics haven't been covered yet.

You should be careful with weight initialization. All-zero initialization is not a good practice. Practically we use a random initialization with normal or uniform distribution to W while leave bias to zero as before. Randomization should be zero-centerd. Carefully choose the standard deviation of your random distribution. Multilayer neural network is no longer a convex optimization problem, so a bad initial value can result in non-convergence.

You'd better use mini-batch stochastic gradient descent rather than use whole dataset each time. This can better prevent you to be trapped into local minimal, and accelerate the learning process (less epochs needed). You can view week 10 of Ng's course for that knowledge.

During your training, you'd better print the loss and accuracy evaluated on both training set and test set. If carefully observed you can see a significant overfitting.

You may get an accuracy of 96% or more this time.

### Deadline
2016.01.31.


## Level 2
In this task we continue to explore more advance skills for training neural network.

To reduce overfitting we use regularization. It add penalties to too large weight to prevent the model overfit to the training set. For detailed information about how to do regularization, look at week 3 of Ng's course. Note that the bias should not be regularized.

In training multilayer neural network we sometime face the problem of local minimum. We use skills called *Momentum* to replace the traditional gradient update. It add the previous updates(multiplied by a factor smaller than 1) to the current gradient for the current update. You can refer to http://ufldl.stanford.edu/tutorial/supervised/OptimizationStochasticGradientDescent/ and https://en.wikipedia.org/wiki/Stochastic_gradient_descent#Momentum for more information. In practice set momentum factor to 0.9 is a good choice.

In the previous homework we use *mean square error* as loss function. Practically for multi-class classification, a softmax loss turns out to be a better choice, which is a simple extension to logistic regression to multi-class case. Please visit http://ufldl.stanford.edu/tutorial/supervised/SoftmaxRegression/ and https://en.wikipedia.org/wiki/Softmax_function to learn something about that.

### Problem Specification
Implement the softmax loss layer, and replace the euclidean one in level 1.

Implement regularization and momentum update. Be careful when choosing your parameters.

Do the same experiments as level 1.

Discussion: should there be activation function in the last fcLayer(just before the softmax)? Do experiment and discuss your result.

### Submission Requirements
The same as before.

### Other Notes
This should be easy. You are expected to get 98% accuracy on test set.

### Deadline
2016.02.04.