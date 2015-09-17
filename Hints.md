It is easier to find a solution to a puzzle when you know the desired final state.   Determining how to go from `START -> FINAL` is simpler than determining how to go from `START -> ?`.  

Edges do not have to be unique, there could be repeated edges which means there are multiple matches.  

Each puzzle usually has solution states in a multiples of 4 since the whole puzzle can be rotated for each solution state.  The solution state with Square A at `[ 0, 0 ]` and Edge 1 in the `[ N ]` orientation will be considered the desired solution state. 