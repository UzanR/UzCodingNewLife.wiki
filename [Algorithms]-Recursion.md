# Example Algorithms of Recursion
### Fibonacci Series, Factorial Finding
### Merge Sort, Quick Sort
### Binary Search
### Tree Traversals and many Tree Problems: InOrder, PreOrder, PostOrder
### Graph Traversals: DFS (Depth First Search) and BFS (Breadth First Search)
### Dynamic Programming Examples
### Divide and Conquer Algorithms
### Towers of Hanoi
### Backtracking Algorithms

# Towers of Hanoi
## Solution: 
There are 3 towers and number of disks of different sizes. The puzzel starts with the disks on one tower in ascending order of size, the smallest at the top, making a conical shape.
## Rule:
* Only one disk may be moved at a time.
* Each move consists of taking the upper disk from one of the towers and sliding it onto another tower, on top of the other disks that may already be present on tower
* No disk may be placed on top of a smaller disk
## Algorithm:
3 towers: Source, Auxiliary, Destination
* Move the top n-1 disks from Source to Auxiliary
* Move the n(th) disk from Source to Destination
* Move n-1 disks from Auxiliary to Destination

<pre>
def TowersOfHanoi(numberOfDisks, startPeg=1, endPeg=3):
    if numberOfDisks:
        TowersOfHanoi(numberOfDisks-1, startPeg, 6-startPeg-endPeg)
        TowersOfHanoi(numberOfDisks-1, 6-startPeg-endPeg, endPeg)
</pre>
