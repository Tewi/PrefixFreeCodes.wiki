
Five phases:
1. **Initialization:** Initialize the Partial Sum deferred data structure with the input, and the first internal node with by grouping the first n0 smallest weights of the input, where 2 <= n0 <= D
2. **Grouping:** Find the weights smaller than the smallest internal node: this corresponds to a run of consecutive _E_ in the _EI_ signature of the instance. Group the consecutive positions of those weights by groups of size _D_ into internal nodes. If the last group has less than _D_ weights, then the created internal node must be padded with the next smallest weights, that can be either external o internal nodes (the first one is internal) 
3. **Docking:** Group the internal nodes by groups of size D until the weight of at least one such internal node becomes equal or larger than the smallest remaining weight: this corresponds to a run of consecutive _I_ in the _EI_signature of the instance.
4. **Mixing:** Rank the smallest unpaired weight among the weights of the available internal nodes by a doubling search starting from the beginning of the list of internal nodes: this corresponds to an occurrence of _IE_ in the _EI_ signature of the instance. Build an internal node with the first _r_ of internal nodes and if _r != D_ the created internal node must be padded with the next smallest weights, that can be either external o internal nodes (the first one is external).
5. **Conclusion:**  There are only internal nodes left, and their weights are all within a factor
of _D_ from each other. Group the nodes batches of size _D_ as in the Docking phase.

