# Bias structure documentation.

| Type         | Name       | Function                               |
|--------------|------------|----------------------------------------|
| double       | bias       | Specifies the value of the bias.       |
| unsigned int | node       | Specifies the node it is connected to. |
| unsigned int | generation | Specifies when this bias developed.    |

# Bias example and explanation.

The Bias is a structure that stores the information about what node a bias is connected to, what generation it belongs to, and what its current value is. It is useful when using a neural network as it allows the sigmoid activation function to be shifted up or down which allows a neural network to be able to classify different and more diverse types of data.

An example of how to manipulate a Bias in code:

```C++
//Create a Bias structure to store the bias information.
Bias myBias;

//Specify what Node it is connected to.
myBias.node = 0;

//Specify the Biases value.
myBias.bias = 0.75;

//Specify which generation it belongs to.
myBias.generation = 0;

```