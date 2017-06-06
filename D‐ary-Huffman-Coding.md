Implementation of the Huffman's algorithm, as described in the paper _"A Method for the Construction of Minimum-Redundancy Codes"_, published in 1952 by David A. Huffman.

The algorithm 

The output from Huffman's algorithm can be viewed as a variable-length code table for encoding a source symbol (such as a character in a file). 

This is an heap-based implementation of the algorithm, runs in time within O(n lg n) in the worst case over instances of sizes n.

It receives as input an array of integer frequencies of symbols and size of the
output alphabet.

It returns an array of the same size containing the associated code lengths
forming an optimal prefix free code for those frequencies.

# Algorithm

Fo

There are mainly two major parts in Huffman Coding
1) Build a Huffman Tree from input characters.
2) Traverse the Huffman Tree and assign codes to characters.

## Building the Huffman Tree

1. Create a leaf node for each symbol and add it to a priority queue.

2. Extract _n0 = (N-2)%(D-1)+2_ nodes with the minimum frequency from the queue and create a new internal node with these nodes as children and with probability equal to the sum of the nodes probabilities. Add the new internal node to the queue.



3. While there is more than one node in the queue:
    1. Remove the _D_ nodes of highest priority (lowest probability) from the queue
    2. Create a new internal node with these  nodes as children and with probability equal to the sum of the two nodes probabilities.
    3. Add the new internal node to the queue.
 

3. The remaining node is the root node and the tree is complete.


# Analysis


Runs in time within O(n lg n) in the worst case over instances of sizes n.
asdasd-asdasd


## Example


Weights:

 1| 2 | 3 | 4 | 5 | 5 | 6 | 7
--- | --- | --- | --- | --- | --- | --- | --- 

![](https://github.com/Tewi/PrefixFreeCodes/blob/master/Esteban/Img/HuffmanExample.png)t

![](https://github.com/Tewi/PrefixFreeCodes/blob/master/Esteban/Img/CodeTree.png)
```python
from DaryHuffman import huffman
```


