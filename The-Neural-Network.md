# Neural Network class documentation

| Return Type        | Member Function  | Parameters                 | Function                                                                                                                          |
|---------------------|------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| none                | NeuralNetwork    | none                       | Default constructor; creates empty neural network.                                                                                |
| none                | NeuralNetwork    | std::string                | Generates a neural network that is based on a saved Genome.                                                                       |
| none                | NeuralNetwork    | Genome                     | Generates a neural network based on a Genome in memory.                                                                           |
| none                | ~NeuralNetwork   | none                       | Cleans up after neural network object                                                                                             |
| void                | updateStructure  | none                       | Updates the structure of the neural network based  on the Genome stored in the neural network.                                    |
| void                | mutateAddWeight  | unsigned int, unsigned int | Adds a weight into a neural network between  two node ID's that are specified.                                                    |
| void                | mutateAddNode    | unsigned int, unsigned int | Deletes previously existing connection and inserts two connections and a node between two node ID's that are specified.           |
| void                | mutateAddBias    | unsigned int               | Adds a bias to a node based on the node ID specified.                                                                             |
| void                | setInputs        | std::vector<double>        | Sets the values in the neural network input nodes to the  values in the vector.                                                   |
| void                | setTraining      | std::vector<double>        | Sets the internal training/correct values that the network is optimizing for.                                                     |
| void                | runForward       | none                       | Runs forward propagation.                                                                                                         |
| void                | runForward       | unsigned int               | Runs forward propagation on a specified number of worker threads.                                                                 |
| void                | gradientDecent   | double                     | Runs gradient decent to optimize weights based on a specified learning rate.                                                      |
| double              | getLMSError      | none                       | Gets the least mean squared error based on the training values in the neural network.                                             |
| void                | saveNetwork      | std::string                | Updates then saves the neural network to a Genome at the directory specified.                                                     |
| void                | loadFromFile     | std::string                | Loads a Genome from a directory then updates the network structure based on the Genome.                                           |
| std::vector<double> | getNetworkOutput | none                       | Returns a vector that holds the current raw network output.                                                                       |
| void                | visualize        | unsigned int, unsigned int,unsigned int=5 | Uses the SFML library to create a visualization of the neural network; takes an x and y size for the window of the visualization as well as an optional argument for an approximation of when the network will update its visualization. |

# The Neural Network object example and explanation

At the core of NEAT and many machine learning algorithms lies the neural network. This is a powerful tool that can take any arbitrary inputs and through a learning process map these inputs to arbitrary outputs. The model is made up from a collection of "Neurons" called nodes. In this project the NeuralNetwork object was made to be as dynamic as possible. The neural network is fed in a [Genome object](https://github.com/pieisbetterthancake/NEAT/wiki/The-Genome) that specifies the topology and structure of the network. This includes information about: the number of input nodes, the number of hidden layers and how many hidden nodes are in each hidden layer, the number of output nodes, the number of biases and where they are connected, along with how the nodes themselves are connected. Because the class itself is made to be as dynamic as possible, it will allow the programmer to model any structure as long as it has inputs and outputs.

An example of creating a Neural network in code is as simple as follows:
```C++
NeuralNetwork network;
network.loadFromFile("directory_to_charzar_file.charzar");
```
This will create a neural network object and construct the proper structure that is provided by the previously defined [Genome](https://github.com/pieisbetterthancake/NEAT/wiki/The-Genome). In order to run the neural network with some inputs the following must be performed:
```C++
//Lets assume that the genome specifies two input nodes.
//Remember that all input values must be normalized between 0 and 1.
    
std::vector<double> inputValues {0.4,0.5};
network.setInputs(inputValues);
```
To run the network and get the least mean squared error from a target value:
```C++
//multithreading can be specified by passing the number of
//worker threads as an argument to this function.
network.runForward();
 
//Assume the Genome specifies five output nodes.
std::vector<double> training {0.1,0.2,0.3,0.4,0.5};
double error = network.getLMSError();
```
And finally perhaps the most important step is the back-propagation algorithm:
```C++
//This parameter describes the learning rate of the back propagation.
network.gradientDecent(0.01);

//Always remember to run the network after optimizing in order to update the outputs.
network.runForward();
```
If the error after this previous step is compared to the original error it will most probably be smaller (There is a chance after the network has been minimized to a local or global minimum and further optimization will actually increase the error temporarily). As this is repeated the error will continue to minimize in increasingly smaller steps. In order to differentiate this from a typical Neural network additional functionality has been added. Particularly this network has the capability to undergo mutations to its topology. mutations allow for the evolutionary aspect of NEAT to be taken advantage of by allowing the structure of the network to change. When a mutation is added to the neural network both the networks structure and the Genome that serves as its instructions are updated accordingly. The implemented mutations are mutations of weights, nodes, and biases. The only type of mutation allowed for are additions to the network's structure as it will be evolved from minimal structure to the needed topology which increases efficiency while decreasing the search space. When a user intends to add a weight or node the nodes that it is in between must be specified. In addition, when a node is being added, there must always be an existing connection already between those nodes. Bias mutations are far simpler and only require the node they are being connected to as an input.

In code, a weight mutation looks as follows:
```C++
//The Neural Network labels the nodes as described in the Genome.
network.mutateAddWeight(0,1);
```
Nodes and Biases are just as simple:
```C++
network.mutateAddNode(0,1);
network.mutateAddBias(1);
```
These changes will add random values to the weights associated and will alter the topology of the network. Before training this will likely decrease the overall fitness of the network but could over time prove to be a useful addition.

