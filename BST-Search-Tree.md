# Definition
**Tree:** is a connected acyclic undirected graph. 

**Rooted tree:** is a connected acyclic directed graph which satisfies the following properties:
- There exists exactly one node that has no parent (root)
- Each node - except for the root - has exactly one parent
- The node having no children are called the **leaves**

Any node and its descendants from a **subtree** of F.

**inner (internal) node:** is a node that is neither root nor leaf.

**Forest:** a graph consisting of trees.

# Tree features:
**r** is denotes as root, **l** denotes as leaf, **u** is node.
- **Depth of node u**: the legth of the r - u path.
- **Height of node u**: d = max(legth(u - l) path).
- **Tree Height**: The height of r.
- **Level of node u**: Tree height - depth of **u**.

# Binary Search Tree
## Definition:
Each node stores some information including a unique key values and perhaps some associated data. Binary tree is a BST if for every node n in tree:
- All key in n's left subtree are less than the key in n.
- All key in n's right subtree are greater than key in n.

**Example:**

![](https://github.com/PhiHuyHoang/CompenhensiveExam/blob/master/BST-BinarySearchTree/BSTExamples.PNG)

## BST Operations:
- lookup: determine whether a key value is in the tree
- insert: a key value
- traversal: of the tree
- remove: a key value from the tree

## Advantages and Disadvantages
**Advantages**
- Fast search
- Fast Insert
- Relatively fast removal

**Disadvantages**
- Complex
- Recursion may be costly
- Speed depends on tree balance
- Storage off addresses of the two children costs memory

## Code
https://github.com/PhiHuyHoang/CompenhensiveExam/tree/master/BST-BinarySearchTree