## What is a Neural Network

A Neural Network is an **Artificial Intelligence** system that uses a series of interconnected nodes, meant to mimic neurons, to find patterns in complex data like pictures, audio samples and language to assist in systems like image and audio recognition aswell as translation. It does this by adjusting and learning connections called _weights_.


These Neural Networks are the backbone of many systems today including the evergrowing AI applications we use everyday. The network in question today is one being used to to recognise grayscale handwritten numbers that are 28x28 from the MNIST database.

***


<img width="500" height="248" alt="MNIST_dataset_example" src="https://github.com/user-attachments/assets/419e67f6-5891-4686-9966-0f8f38e89fa1" />

_sample images from the MNIST database_

The nodes or "Neurons" these systems use are really just numbers between 0 and 1, and in the example of the handwritten numbers, record the values of the grayscale in the images. These values are called the activation, and are considered to be 'activated' if the value is high enough.

We use this value in a function:
 Z = $W \cdot X + b$
_where W is the weight and b is the bias_
This is to decide if the neuron should fire on an pixel. The weight is essentially the importance of a pixel being present in that area. For example if the model is trying to look for a loop at the top of an image, the presence of a pixel there will be more important than one in the corner.

***
 
<img width="1245" height="652" alt="image" src="https://github.com/user-attachments/assets/d8a05d3d-8f23-4135-b7a4-7f8594fd7ee1" />


The bias is the threshold of how easy it is for the neuron to fire. In this context it would be how dark or light the ink would have to be to be recognised as a stroke.

You may recognize this equation as a straight line. This is essential, as over the course of the training, this line will become a boundary; for example, between what a 3 is and what an 8 is. By calculating the error between the prediction and the actual label, the system uses backpropagation to calculate the necessary adjustments for the weights and biases. This iterative process allows the decision boundary to shift and rotate until it accurately separates the different classes of digits in the high-dimensional space.

However this linearity would inherently ruin the neural network, as the patterns we see in real life are rarelt linear. To avoid this we put these linear values through ReLU (Rectified Linear Unit).

The math behind ReLU is simple;

$$f(z) = \max(0, z)$$

* If the input $z$ is positive, the output is $z$.
* If the input $z$ is negative, the output is 0.

If the input is low enough, we ignore it entirely, and we otherwise consider it.

