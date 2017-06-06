In 1952 by David A. Huffman published a paper which described a method for constructing an optimal prefix code. The paper suggests a heap-based algorithm performing `O(nlogn)` computations.

Most implementations of the Huffman coding have a fixed output alphabet of size 2. While this is reasonable since computers works with bits which only have two states, there are cases where more than two coding symbols are preferable. Here it is analysed the general case, for an output alphabet of an arbitrary size _D_ .

# Algorithm

There are mainly two major parts in Huffman Coding
1) Build a Huffman Tree from input characters.
2) Traverse the Huffman Tree and assign codes to characters.

### Building the Huffman Tree

For an input of `N` weights and for an output alphabet of size `D`, we build a D-ary tree as it follows:

1. Create a leaf node for each symbol and add it to a priority queue.

2. Extract `n0 = (N-2)%(D-1)+2` nodes with the minimum weight from the queue and create a new internal node with these nodes as children and with weight equal to the sum of the `n0` nodes weights. Add the new internal node to the queue.



3. While there is more than one node in the queue:
    1. Remove `D` nodes with the lowest weights from the queue.
    2. Create a new internal node with these  nodes as children and with weight equal to the sum of the `D` nodes probabilities.
    3. Add the new internal node to the queue.
 

3. The remaining node is the root node and the tree is complete.



### Assign codes

Traverse the tree starting from the root. Maintain an auxiliary array. Enumerate the children of the node, from 0 to D. While moving to a child add to the array the enumeration assign to that child. When a leaf node is encountered the auxiliary array will consist of the prefix code corresponding to that weight.

# Analysis

The priority queue is implemented using a min-heap, the creation of such data structure is `O(NlogN)`.


There are a total of `(N-1)/(D-1)` inner nodes in the D-ary Tree. Every internal node of the tree is full (minus the one with least weight, but lets assume that is full too), and for the creation of each one of the inner nodes que make `D` operations on the queue of cost `O(logN). So the total cost of building the tree is `O( (N-1)/(D-1)*(DlogN) ) = O (N)`

Finally, when assigning codes the algorithm traverse each node once, which costs `O( N + (N-1)/(D-1) ) = O(N)`

The complexity of the algorithm is then `O(NlogN)`.

## Example

For an output alphabet of size `D = 3` and the following weights ` 1 2 3 4 5 5 6 7 `

The follwing ensembles are made when constructing the D-ary Huffman tree

![](https://github.com/Tewi/PrefixFreeCodes/blob/master/Esteban/Img/HuffmanExample.png)

Which results in the follwing tree

![](https://github.com/Tewi/PrefixFreeCodes/blob/master/Esteban/Img/CodeTree.png)

And so the assigned codes are 

Weight | Code
--- | ---
7 | 0
3 | 10
4 | 12
5 | 20
5 | 21
6 | 22
1 | 110
2 | 111


# Implementation

The implementation of the algorithm is written in python
```python
from DaryHuffman import huffman
```

It receives as input an array of frequencies/weights of symbols and size of the output alphabet.

It returns an array of the same size containing the associated code lengths forming an optimal prefix free code for those frequencies.


