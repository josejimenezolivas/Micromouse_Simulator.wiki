Randomly generating a maze, used to spawn new micromouse environments. 

[Source of Help](https://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap)

If you are familiar with [**Kruskal's Algorithm**](https://www.geeksforgeeks.org/kruskals-minimum-spanning-tree-algorithm-greedy-algo-2/) in creating a minimum spanning tree then this maze generation algorithm is a recap of Kruskal's Algorithm in a special use-case. Otherwise, if you are not familiar the following document does not assume so. Enjoy.
_______________________________

#### Definition
To define our maze, let any arbitrary pair of cells have a path to each other. For now, let us define that the arbitrary pair of cells only have one unique path to each other. 

The [maze can be represented by a graph](https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/maze-graph.png) where each node is a cell in the maze and an undirected edge between adjacent nodes represent an open path. Also, note by our definition the graph has no cycles because an "_arbitrary pair of cells only have one unique path to each other_".

#### Algorithm Approach
By the maze definition, every cell in the maze can be visited by running depth-first search ([DFS](https://www.hackerearth.com/practice/algorithms/graphs/depth-first-search/tutorial/)) on any starting cell. In other words, you can start at any cell in the maze and be guaranteed that you can walk to every other cell in the maze without having to jump over walls. In graph theory, this is a [tree](https://www.javatpoint.com/graph-theory-tree-and-forest). 

The problem that started off as creating a random maze is now boiled down to creating a random tree from a set of nodes. The approach we did on creating a random tree is known as Kruskal's algorithm. The pseudocode is as follows:

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/Maze%20Generation%20Pseudocode.png" width="80%">

Example: **_G_** and **_G_ with no edges** respectively

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/fully%20connected%20graph.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/forest%20of%20nodes.png" width="20%">



#### Algorithm Visualization 

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/mazegeneration.gif" width="20%">

##### Visualization Concept
1. Start off with a forest of nodes
2. Make each node be its own set

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/forest%20of%20nodes.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%201.png" width="20%"> 

3. Pick a random edge: (_u_, _v_)
4. If _u_ and _v_ are not in the same set, legitimize the edge and union disjoint sets.

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%203.png" width="20%"><img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%204.png" width="20%">

5. Repeat...

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%205.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%206.png" width="20%"> 

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%207.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%208.png" width="20%">

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%209.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2010.png" width="20%">

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2011.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2012.png" width="20%">

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2013.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2014.png" width="20%">

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2015.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2016.png" width="20%">

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2017.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2018.png" width="20%">

<img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2019.png" width="20%"> <img src="https://github.com/jimenezjose/Micromouse_Simulator/blob/master/images/wiki/MazeGeneration/maze%20gen%2020.png" width="20%">

##### Realistic Micromouse Environment
The problem with the approach above for a micromouse simulation is that there exists only one unique path from start cell to goal cell due to the tree structure of the maze. In this current environment the micromouse is not tested to find the most **optimal path** in the maze.

To mitigate this issue, complexity is added to the maze by introducing cycles. This can be done by simply adding an arbitrary amount of complementary edges that are not present in the maze. Now in this new environment, the micromouse will be tested for its correctness to finding the shortest path to the center of the maze.

###### Author: Jose Jimenez-Olivas
###### Date:   January 9, 2020
