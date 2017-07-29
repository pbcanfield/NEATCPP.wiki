# The Genome class documentation

| Return type               | Member function           | Parameters                 | Function                                                                                       |
|---------------------------|---------------------------|----------------------------|------------------------------------------------------------------------------------------------|
| none                      | Genome                    | none                       | Default constructor, creates a empty genome.                                                   |
| none                      | Genome                    | unsigned int, unsigned int | Creates a Genome that is fully connected between only output and input nodes.                  |
| none                      | Genome                    | std::string                | Loads a genome from a specified .charzar file.                                                 |
| void                      | addGenene                 | Gene                       | Adds a gene into the genome. The gene specifies the connections between nodes.                 |
| void                      | addBias                   | Bias                       | Adds a bias into Genome. The Bias specifies what node it is connected to.                      |
| void                      | setInput                  | unsigned int               | Sets the number of Input nodes in the genome.                                                  |
| void                      | setHidden                 | std::vector<unsigned int>  | Sets the number of hidden layers and the number of hidden nodes in those layers in the genome. |
| void                      | setOutput                 | unsigned int               | Sets the number of output nodes in the genome.                                                 |
| void                      | updateConnectionStructure | unsigned int               | Updates the Node Ids, stored in genes and biases, after a node addition mutation is made.      |
| void                      | removeConnection          | unsigned int, unsigned int | Removes a gene from the genome based on the node ID's it is between.                           |
| void                      | addInput                  | none                       | Adds an input node to the genome.                                                              |
| void                      | addHidden                 | unsigned int               | Adds a hidden node to a spcified layer ID to the genome.                                       |
| void                      | insertHidden              | unsigned int               | Inserts a hidden layer with one node in it to a specified layer ID to the genome.              |
| void                      | addOutput                 | none                       | Adds an output node to the genome                                                              |
| void                      | saveGenome                | std::string                | Saves the genome to a binary charzar file at the specified directory.                          |
| void                      | loadFromFile              | std::string                | Loads a genome from the specified directory into the genome.                                   |
| void                      | copyIntoGenome            | Genome &                   | Copies a genome from memory into this genome.                                                  |
| std::vector<Gene>         | getGeneVector             | none                       | Returns the entire vector of genes in the genome.                                              |
| std::vector<Bias>         | getBiasVector             | none                       | Returns the entire vector of biases in the genome.                                             |
| Gene &                    | getGene                   | unsigned int               | Returns a reference to a gene at a position in the genome.                                     |
| Bias &                    | getBias                   | unsigned int               | Returns a reference to a bias at a position in the genome.                                     |
| unsigned int              | getGenomeSize             | none                       | Returns the size of the gene vector.                                                           |
| unsigned int              | getBiasSize               | none                       | returns the size of the bias vector.                                                           |
| unsigned int              | getInput                  | none                       | Return the number of output nodes.                                                             |
| std::vector<unsigned int> | getHidden                 | none                       | Return a vector containing the number of hidden nodes in each hidden layer.                    |
| unsigned int              | getOutput                 | none                       | Return the number of output nodes.                                                             |

# The Genome object example and explanation

The Genome is an object that provides information about the structure of the network and what its current weights and biases are. The Genome mainly contains information about: the number and structure of the nodes in a neural network, the connections between particular nodes and the values of these connections, the generation that these connections belong to, the biases in the neural network, and the generation these biases belong to.

An example of what a sample genome might look like is as follows:
```C++
#include "Genome.h"

//We need to create a few temp objects to store the information for the network.
Gene gene;
Bias bias;
Genome code;

//This specifies the number of nodes in each layer of the hidden layer
std::vector<unsigned int> topo {2,2};
    
//This means there are 2 input and 2 output nodes.
code.setInput(2);
code.setHidden(topo);
code.setOutput(2);

//Set the biases values to 0.5 and the generation to 0 while attaching it to node number 2.
bias.bias = 0.5;
bias.generation = 0;
bias.node = 2;
    
//inID and outID specify which nodes to connect to.
gene.weight = 1;
gene.inID = 0;
gene.outID = 2;
code.addGene(gene);
gene.inID = 1;
gene.outID = 2;
code.addGene(gene);
gene.inID = 1;
gene.outID = 3;
code.addGene(gene);
gene.inID = 2;
gene.outID = 4;
code.addGene(gene);
gene.inID = 3;
gene.outID = 5;
code.addGene(gene);
gene.inID = 4;
gene.outID = 6;
code.addGene(gene);
gene.inID = 4;
gene.outID = 7;
code.addGene(gene);
gene.inID = 5;
gene.outID = 6;
code.addGene(gene);
gene.inID = 5;
gene.outID = 7;
code.addGene(gene);

//Save Genome to .charzar file.
code.saveGenome("TestGenome.charzar");
```
This will specify all the information needed to generate a neural network that has 2 input nodes, 2 hidden layers with 2 nodes each, and 2 output nodes. The way these nodes are connected is through a node labelling system that has the first input node labelled 0 all the following are labelled from top to bottom to the last output node.

The Genomes are saved to ".charzar" files that use binary reads and writes for both memory and speed efficiency. One disadvantage to using this system is that .charzar files may be specific to one specific architecture. For example a file generated on a 32-bit machine will not be compatible with a 64-bit machine. Furthermore it may not even be compatible with another 32-bit machine. Therefore, it is safest to only use .charzar files locally.