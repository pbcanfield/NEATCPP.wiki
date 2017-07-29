# Gene structure documentation

| Type         | Name       | Function                                      |
|--------------|------------|-----------------------------------------------|
| unsigned int | inID       | Specifies the first node it is connected to.  |
| unsigned int | outID      | Specifies the second node it is connected to. |
| double       | weight     | Stores the value of the weight.               |
| unsigned int | generation | Specifies when this connection developed.     |

# Gene example and explanation

The Gene is simply a storage container that stores the information needed for a connection between objects. It stores the first Node it is connected to as an unsigned int and is called the inID. The nodes are labelled in the convention described in the [Genome](https://github.com/pieisbetterthancake/NEAT/wiki/The-Genome). The second thing the Gene stores is the outID or the second node it is connected to. The Gene also stores the value of the weight that it represents and the generation it belongs to.

An example of how to create a Gene and manipulate its values in code:

```C++
//Create a Gene struct without manipulating any of its internal values.
Gene myGene;

//Specify the first node ID.
myGene.inID = 0;

//Specify the second node ID.
myGene.outID = 1;

//Specify the weight value of this connection.
myGene.weight = 0.75;

//Specify which generation it belongs to.
myGene.generation = 0;
```