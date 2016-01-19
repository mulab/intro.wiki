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

### Submission Requirments
Please submit you code along with your report which contains simple illustration of you code and analysis of your result. Email to hqythu@gmail.com. Your submission should not contain dataset file or saved model(which is toooooo large).

### Other Notes
For your convenience, I upload the .mat file for the full MNIST dataset (http://pan.baidu.com/s/1o7gj89s). The full dataset contains 60000 training images and 10000 test images. Each image is 28*28 and is represented as a vector of 784 numbers, and each image is assigned a label range from 1 to 10 to represent the corresponding number(this is for subscript convention for MATLAB, since MATLAB array subscript start from 1. So we made label 0 to be 10). Images is normalized to 0~1(which origin should be gray-scale of 0~255).

The mat file contains four matrix: train_x, train_y, test_x, test_y. Each image is a column in this matrix, so train_x is a 784*60000 matrix.

You can only use training data to train your model.

If properly implemented, you are expected to get a test accuracy of about 90%.

### Deadline
2016.01.24. If it is easy for you, quickly finish this and head for level 1.


## Level 1
Building a multi-layer neural network for the same MNIST classification task.