Implementation of the Huffman's algorithm, as described in the paper _"A Method for the Construction of Minimum-Redundancy Codes"_, published in 1952 by David A. Huffman.

The algorithm 

The output from Huffman's algorithm can be viewed as a variable-length code table for encoding a source symbol (such as a character in a file). 

This is an heap-based implementation of the algorithm, runs in time within O(n lg n) in the worst case over instances of sizes n.

It receives as input an array of integer frequencies of symbols and size of the
output alphabet.

It returns an array of the same size containing the associated code lengths
forming an optimal prefix free code for those frequencies.


Runs in time within O(n lg n) in the worst case over instances of sizes n.
asdasd-asdasd


## Example


Weights:

 1| 2 | 3 | 4 | 5 | 5 | 6 | 7
--- | --- | --- | --- | --- | --- | --- | --- 


7
6
5
5
4
3 
 \
2 |
1 |
 /



## How to use
### Import


```python
from DaryHuffman import huffman
```


