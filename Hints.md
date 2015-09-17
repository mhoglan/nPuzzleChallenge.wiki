### board coordinates
The coordinate system for the boards is with `[0,0]` in the TOP LEFT.  Thank the decisions back in the history of CRTs and analog.

```
Board
---------------------------------
|       1       |       7       |
|               |               |
|   4 [0,0] 2   |   6 [0,1] 2   |
|               |               |
|       3       |       5       |
---------------------------------
|       3       |       11      |
|               |               |
|  10 [1,0] 8   |   7 [1,1] 12  |
|               |               |
|       9       |       8       |
---------------------------------
```

### know where you are going
It is easier to find a solution to a puzzle when you know the desired solution state.   Determining how to go from `START -> FINAL` is simpler than determining how to go from `START -> ?`.  

### playing by the rules
When trying to find the solution state, it is easier to figure out when you do not play the rules.  Once known, you can then play by the rules to execute the transition.  This is a common strategy in puzzle solving algorithms.  Check out the various actions that can be used in the API.

### multiple edge matches
Edges do not have to be unique, there could be repeated edges which means there are multiple matches.  

### piece matcher
It could be useful to have an utility which can match edges to pieces.  Given a list of edges determine if the piece contains those edges in some orientation.  Think about how to make a mask (with wildcard edges).  The JSON view of the challenge can be useful to interact with for getting a representation.

### solution choice
Each puzzle usually has solution states in a multiples of 4 since the whole puzzle can be rotated for each solution state.  The solution state with Square A at `[ 0, 0 ]` and Edge 1 in the `[ N ]` orientation will be considered the desired solution state. 

The heuristics `isFirstSquareA` and `isFirstEdge1` in the evaluation report will help identify this.

### cloning
Using the `clone` action allows you to create a new instance of the challenge from an existing one.  This can be used to allow you to work concurrently which is useful when you have divergent paths for choices.
