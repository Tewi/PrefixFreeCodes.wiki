 # Algorithm


Five phases:
1. **Initialization:** Initialize the Partial Sum deferred data structure with the input, and the first internal node with by grouping the first `n0 = (N-2)%(D-1)+2` smallest weights of the input, where `2 <= n0 <= D`.



2. **Grouping:** Find the weights smaller than the smallest internal node: this corresponds to a run of consecutive _E_ in the _EI_ signature of the instance. Group the consecutive positions of those weights by groups of size _D_ into internal nodes (if there was an unfinished internal node from the steps before, start filling that node with first externals). If the last group has less than _D_ weights, then the created internal node must be finished later with the next smallest weights, that can be either external o internal nodes (the first following one must be the smallest internal), and this corresponds to a mixed node.
3. **Docking:** If there was an unfinished internal node, insert the fist smallest nodes until it's filled or there are no more left. Group the remaining internal nodes by groups of size D until the weight of at least one such internal node becomes equal or larger than the smallest remaining weight: this corresponds to a run of consecutive _I_ in the _EI_ signature of the instance.

4. **Mixing:** Rank the smallest unpaired weight among the weights of the available internal nodes by a doubling search starting from the beginning of the list of internal nodes: this corresponds to an occurrence of _IE_ in the _EI_ signature of the instance. Select the first _r_ of internal nodes. If there was an unfinished internal node, insert the first smallest of these _r_ nodes in the unfinished internals until it's filled or there are no more left. Start creating internal nodes with the remaining of the _r_ nodes by grouping them of `D` nodes. If a node was left unfinished then it must be padded with the next smallest weights, that can be either external o internal nodes (the first one must be the smallest external if there is any). If there are any external nodes left then continue from step 2.

5. **Conclusion:**  There are only internal nodes left, and their weights are all within a factor
of _D_ from each other. Group the nodes batches of size _D_ as in the Docking phase.



