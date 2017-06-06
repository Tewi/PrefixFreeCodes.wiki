In the paper "Optimal Prefix Free Code with Partial Sorting" published in 2016, Jérémy Barbay describes an algorithm computing an optimal prefix free code for `N` unsorted positive weights in less time than required to sort them on many large classes of instances, identified by a new measure difficulty for this problem, the alternation _alfa_. Using a deferred data structure the complexity of the algorithm has a complexity of `O(N(1 + log(alfa)))` which has an upper bound `O(NlogN)`.

Here it is analysed the general case of the GDM algorithm, for an output alphabet of an arbitrary size D.


### Alternation _alfa_

Given an instance of the optimal prefix free code problem formed by `N` positive weights , its _EI_ signature is a string over the alphabet _{E, I}_  (where _E_ stands for "External" and _I_ for "Internal"), where each the _i_-th character marks the _i_-th step of the algorithm suggested by Huffman whether an external or internal node is chosen as the minimum. 

_alfa_ is defined then as the number of number of blocks formed only of _E_'s in a given _EI_ signature.


# Partial Sum Deferred Data Structure

Given `N` unsorted positives weights, the Partial Sum Deferred Data structure supports _Q_ operations of type `rank`, `select` and `partialSum` in time within `O(N(1 + logQ) + Q(1 + log(N))`

`rank(x)`: gives the number of elements which are stricly smaller than _x_.

`select(r)`: returns the value of the _r_-th smallest value (countes with multiplicity)

`partialSum(r)`: calculates the sum of the _r_ smallest values

# Algorithm


Five phases:
1. **Initialization:** Initialize the Partial Sum deferred data structure with the input, and the first internal node with by grouping the first `n0 = (N-2)%(D-1)+2` smallest weights of the input, where `2 <= n0 <= D`.


2. **Grouping:** Find the weights smaller than the smallest internal node: this corresponds to a run of consecutive _E_ in the _EI_ signature of the instance. Group the consecutive positions of those weights by groups of size _D_ into internal nodes (if there was an unfinished internal node from the steps before, start filling that node with first externals). If the last group has less than _D_ weights, then the created internal node must be finished later with the next smallest weights, that can be either external o internal nodes (the first following one must be the smallest internal), and this corresponds to a mixed node.
3. **Docking:** If there was an unfinished internal node, insert the fist smallest nodes until it's filled or there are no more left. Group the remaining internal nodes by groups of size D until the weight of at least one such internal node becomes equal or larger than the smallest remaining weight: this corresponds to a run of consecutive _I_ in the _EI_ signature of the instance.

4. **Mixing:** Rank the smallest unpaired weight among the weights of the available internal nodes by a doubling search starting from the beginning of the list of internal nodes: this corresponds to an occurrence of _IE_ in the _EI_ signature of the instance. Select the first _r_ of internal nodes. If there was an unfinished internal node, insert the first smallest of these _r_ nodes in the unfinished internals until it's filled or there are no more left. Start creating internal nodes with the remaining of the _r_ nodes by grouping them of `D` nodes. If a node was left unfinished then it must be padded with the next smallest weights, that can be either external o internal nodes (the first one must be the smallest external if there is any). If there are any external nodes left then continue from step 2.

5. **Conclusion:**  There are only internal nodes left, and their weights are all within a factor
of _D_ from each other. Group the nodes batches of size _D_ as in the Docking phase.

## Analysis

**Initialization:** 

The initialization of the Partial Sum deferred data is `O(NlogN)`. The construction of the firs internal node consists of a constant number of data operations: a `select`of the first `n0` weights and `partialSum` of those.


**Grouping:** 



Find the weights smaller than the smallest internal node: this corresponds to a run of consecutive _E_ in the _EI_ signature of the instance. Group the consecutive positions of those weights by groups of size _D_ into internal nodes (if there was an unfinished internal node from the steps before, start filling that node with first externals). If the last group has less than _D_ weights, then the created internal node must be finished later with the next smallest weights, that can be either external o internal nodes (the first following one must be the smallest internal), and this corresponds to a mixed node.
3. **Docking:** If there was an unfinished internal node, insert the fist smallest nodes until it's filled or there are no more left. Group the remaining internal nodes by groups of size D until the weight of at least one such internal node becomes equal or larger than the smallest remaining weight: this corresponds to a run of consecutive _I_ in the _EI_ signature of the instance.

4. **Mixing:** Rank the smallest unpaired weight among the weights of the available internal nodes by a doubling search starting from the beginning of the list of internal nodes: this corresponds to an occurrence of _IE_ in the _EI_ signature of the instance. Select the first _r_ of internal nodes. If there was an unfinished internal node, insert the first smallest of these _r_ nodes in the unfinished internals until it's filled or there are no more left. Start creating internal nodes with the remaining of the _r_ nodes by grouping them of `D` nodes. If a node was left unfinished then it must be padded with the next smallest weights, that can be either external o internal nodes (the first one must be the smallest external if there is any). If there are any external nodes left then continue from step 2.

5. **Conclusion:**  There are only internal nodes left, and their weights are all within a factor
of _D_ from each other. Group the nodes batches of size _D_ as in the Docking phase.



## Example

For an output alphabet of size `D = 3` and the following weights ` 1 2 3 4 5 5 6 7 `

### Initialization

There are 8 weights, `n0 = 2`

![](https://github.com/Tewi/PrefixFreeCodes/blob/master/Esteban/Img/Init.png)

### First GDM

![](https://github.com/Tewi/PrefixFreeCodes/blob/master/Esteban/Img/Phase1.png)


### Second GDM
![](https://github.com/Tewi/PrefixFreeCodes/blob/master/Esteban/Img/Phase2.png)

Conclusion phase was not necessary, as only one internal node remained 



