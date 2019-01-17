# Graph
## Directed Graph
![](https://computersciencewiki.org/images/c/c6/Directed_graph.png)

A sequence of nodes(v0,v1,..vn) 
- **u-v path**: if u= v0 and v=vn moreover for all 0<=i<i+1<=n(vi,vi+1) is an edge. (0,1)
- **loop**: if u = v and there exits a (u,u) edge then u-u path is loop. (0,0)
- When (i,j) is an edge, i is a *parent* of j and j is *child* of i.
- **cycle**: a nontriial (length>=1) path whose beginning is also its end. (0,2,0).
	- a cycle is simple if the is *no* repetition except for the starting point. example:
	(0,2,0,1,3,2) is not simple.
- **cyclic** is a graph when it contains cycle.
- **acyclic** is a graph when it contains no cycle.
- **If there exists a path between 2 nodes then there must exist an acyclic path as well since any cycle of the path may be substituted by one node**
## Undirected Graph
![](https://www.e-education.psu.edu/geog597i_02/sites/www.e-education.psu.edu.geog597i_02/files/Lesson8/Geog597i_Lesson8_directedgraph.jpg)
- An edge (u,v) is not an ordered pair but a set {u,v}
- if (u,v) is an edge we sall that u,v are **neighbours**.
- Cycle we want only simple cycles. simpel cycle is defined as a path of length >= 3.
## Store
### List
- **Use**: When the graph is rare (has few edges), the adjacency list data structure use less storage.
- List node contain an integert and a pointer (32+32=64 bits), with x edges this costs 64x bits.
### Matrix ( Array)
- **Use**: When the graph is dense (has many edges), the adjacency matrix data structure use less storage.
- The pointer array needs 32n bits for n node.

32n + 64x < n^2
x< n^2/64 - n/2

-> For large n, use list if the number of edges is less than the square of nodes divided by 64.
