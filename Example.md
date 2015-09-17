Lets download and run the container

```
❯❯❯ docker pull mhoglan/npuzzlechallenge
latest: Pulling from docker.io/mhoglan/npuzzlechallenge
f4fddc471ec2: Pull complete
b22d3d78758f: Pull complete
8a7a34ccf66d: Pull complete
cff86c33c6e3: Pull complete
ea643d205246: Pull complete
b0964feb01f0: Pull complete
809429a45417: Already exists
Digest: sha256:f63987adbbee41b526e61cbb0a6bd44f93bc097412ecca5127f9b5f1703e2633
Status: Downloaded newer image for docker.io/mhoglan/npuzzlechallenge:latest
❯❯❯ docker run -d --name=npuzzlechallenge -p 8080:8080 -p 8081:8081 mhoglan/npuzzlechallenge
```

Lets start a challenge that has a puzzleId of 200

```
❯❯❯ curl -s --data "puzzleId=200" -D - -X POST http://172.17.0.1:8080/challenges -o /dev/null
HTTP/1.1 201 Created
Date: Thu, 17 Sep 2015 16:51:27 GMT
Location: http://172.17.0.1:8080/challenges/2
Content-Length: 0
```

The location returned in the header will contain the location of the instance for the challenge.

We can view the JSON of the challenge by doing a GET against the resource

```
 ❯❯❯ curl http://172.17.0.1:8080/challenges/2
{"board":[[{"id":"A","edges":[4,1,2,3]},{"id":"B","edges":[7,2,5,6]}],[{"id":"C","edges":[3,8,9,10]},{"id":"D","edges":[11,12,8,7]}]],"rows":2,"cols":2,"puzzleId":"200","pieces":[{"id":"A","edges":[4,1,2,3]},{"id":"B","edges":[7,2,5,6]},{"id":"C","edges":[3,8,9,10]},{"id":"D","edges":[11,12,8,7]}],"usedPieces":[{"id":"A","edges":[4,1,2,3]},{"id":"B","edges":[7,2,5,6]},{"id":"C","edges":[3,8,9,10]},{"id":"D","edges":[11,12,8,7]}],"unusedPieces":[]}
```

A text view of the challenge can be seen also

```
 ❯❯❯ curl http://172.17.0.1:8080/challenges/2/view
Board
---------------------------------
|       4       |       7       |
|               |               |
|   3   A   1   |   6   B   2   |
|               |               |
|       2       |       5       |
---------------------------------
|       3       |       11      |
|               |               |
|   10  C   8   |   7   D   12  |
|               |               |
|       9       |       8       |
---------------------------------

Unused Pieces: 0
```

Already we can see that there are edges mismatching and pieces are not in the right orientation.

We can see this visually in the image view also in the browser at:

http://172.17.0.1:8080/challenges/2challenges/2/viewimage

There is an evaluation report that can be viewed for the current state of the challenge

```
❯❯❯ curl http://172.17.0.1:8080/challenges/2/evaluate
{"unusedPiecesCount":0,"usedPiecesCount":4,"edgeConflictsCount":8,"squareConflictsCount":4,"isFirstSquareA":true,"isFirstEdge1":false,"solved":false,"
```

We can tell from this JSON response that we have 8 edge conflicts along with other useful hueristics.  We can also see that the current state of the puzzle is not solved.

Lets go ahead and rotate square A which is located at `[0,0]`.  We will rotate with the `squareId1` parameter.

```
❯❯❯ curl -s --data "squareId1=A" -D - -X POST http://172.17.0.1:8080/challenges/2/action/rotate
HTTP/1.1 200 OK
Date: Thu, 17 Sep 2015 16:53:13 GMT
Content-Length: 0
```

We can view the challenge state and see the change.

```
❯❯❯ curl http://172.17.0.1:8080/challenges/2/view
Board
---------------------------------
|       3       |       7       |
|               |               |
|   2   A   4   |   6   B   2   |
|               |               |
|       1       |       5       |
---------------------------------
|       3       |       11      |
|               |               |
|   10  C   8   |   7   D   12  |
|               |               |
|       9       |       8       |
---------------------------------

Unused Pieces: 0
```

Lets go ahead and rotate square A two more times to get edge 1 in the N orientation.  We can do this with the `x1` and `y1` parameters also.

```
❯❯❯ curl -s --data "x1=0&y1=0" -D - -X POST http://172.17.0.1:8080/challenges/2/action/rotate
HTTP/1.1 200 OK
Date: Thu, 17 Sep 2015 16:53:36 GMT
Content-Length: 0
❯❯❯ curl -s --data "x1=0&y1=0" -D - -X POST http://172.17.0.1:8080/challenges/2/action/rotate
HTTP/1.1 200 OK
Date: Thu, 17 Sep 2015 16:53:38 GMT
Content-Length: 0
```

View the challenge state, we can see square A is now in the right orientation.

```
❯❯❯ curl http://172.17.0.1:8080/challenges/2/view
Board
---------------------------------
|       1       |       7       |
|               |               |
|   4   A   2   |   6   B   2   |
|               |               |
|       3       |       5       |
---------------------------------
|       3       |       11      |
|               |               |
|   10  C   8   |   7   D   12  |
|               |               |
|       9       |       8       |
---------------------------------

Unused Pieces: 0
```

Checking the evaluation report, we can see the `firstEdge1` heuristic is now true.

```
❯❯❯ curl http://172.17.0.1:8080/challenges/2/evaluate
{"unusedPiecesCount":0,"usedPiecesCount":4,"edgeConflictsCount":6,"squareConflictsCount":4,"isFirstSquareA":true,"isFirstEdge1":true,"solved":false,"firstEdge1":true,"firstSquareA":true} 
```

We would continue on doing actions against the challenge till we reach the state where `solved` is true.

When finished, we can remove the challenge with a `DELETE` which will also return the view of the challenge in the response before it deletes.

```
❯❯❯ curl -X DELETE http://172.17.0.1:8080/challenges/2
Board
---------------------------------
|       1       |       7       |
|               |               |
|   4   A   2   |   6   B   2   |
|               |               |
|       3       |       5       |
---------------------------------
|       3       |       11      |
|               |               |
|   10  C   8   |   7   D   12  |
|               |               |
|       9       |       8       |
---------------------------------

Unused Pieces: 0
```
