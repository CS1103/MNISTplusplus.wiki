# Neural Network in MNIST++

The neural network implementation is divided into two main parts: `NeuralNetwork` class and the `NeuralLayer` class. We will cover both of them in this section and a explanation of backpropagation algorithm. Finally the `Dataset` class for training and testing the neural network.

## NeuralLayer Class

The `neural_layer` class in C++ represents a single layer in a neural network, containing a weight matrix (`w`), a bias matrix (`b`), and functions for forward and backward propagation, as well as gradient descent. This class allows creation of a neural layer with specified input and output sizes, with optional user-defined weight and bias matrices. The forward propagation functions apply the rectified linear unit (ReLU) or softmax activation functions, and return the resulting weighted sum and activation matrices. Backward propagation functions update the weight and bias matrices using ReLU or softmax activation function derivatives. The gradient descent function then uses these updates along with a given learning rate and batch size to refine the weight and bias matrices. The class also provides getter functions for accessing the layer's input size, output size, weight matrix, bias matrix, and the gradients of these matrices. This class enables developers to easily construct and manipulate neural network layers in machine learning applications.

For more information about the `neural_layer` class, please visit the [Neural Layer Class](https://github.com/CS1103/MNISTplusplus/wiki/neural_layer).


## NeuralNetwork Class

The `neural_network` class in C++ represents a feedforward neural network that consists of multiple `neural_layer` objects. It provides functions for adding layers to the network, performing forward and backward propagation, and serializing and deserializing the network. The class includes methods to return the output prediction given an input, calculate the cost between the target and predicted output, update the weights and biases of each layer, and access specific layers and the learning rate of the network. It offers a high-level interface for creating, training, and using neural networks in machine learning tasks.

For more information about the `neural_network` class, please visit the [Neural Network Class](https://github.com/CS1103/MNISTplusplus/wiki/neural_network).

## Backpropagation Algorithm

## Dataset Class

The `Dataset` class in C++ represents a dataset of digit images used for MNIST digit recognition tasks. This class is a singleton, meaning that only one instance of the class can exist at a time. The class includes private members to store the training data, test data, and indices used for random data selection. It also includes public members indicating the sizes of the training and test datasets. The constructor, which is private, loads the MNIST dataset and initializes the training and test data. To ensure the class remains a singleton, the copy constructor and assignment operator are deleted. The class offers methods to extract training batches, retrieve the full training and test datasets, and get the singleton instance of the `Dataset` class. The singleton instance is thread-safe due to a mutex. Overall, this class provides a convenient and safe method for accessing and handling the MNIST digit recognition dataset.

For more information about the `Dataset` class, please visit the [Dataset Class](https://github.com/CS1103/MNISTplusplus/wiki/dataset)