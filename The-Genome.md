# The Genome object

The Genome is a set of information that provides information about the structure of the network and what its current weights and biases are. The Genome mainly contains information about: the number and structure of the nodes in a Neural Network, the connections between particular nodes and the values of these connections, the generation that these connections belong to, the biases in the neural network, and the generation these biases belong to.

An example of what a sample genome might look like is as follows:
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

This will specify all the information needed to Generate a Neural network that has 2 input nodes, 2 hidden layers with 2 nodes each, and 2 output nodes. The way these nodes are connected is through a node labelling system that has the first input node labelled 0 all the following are labelled from top to bottom to the last output node.

The Genomes are saved to ".charzar" files that use binary reads and writes for both memory and speed efficiency. One disadvantage to using this system is that .charzar files may be specific to one specific architecture. For example a file generated on a 32-bit machine will not be compatible with a 64-bit machine. Furthermore it may not even be compatible with another 32-bit machine. Therefore it is safest to only use .charzar files locally.