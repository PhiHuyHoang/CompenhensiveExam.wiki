# Definition
- a finite sequence of 0 or more elements
# List fundamentals
- List length: the number of nodes in the list
- Empty List: the list length is 0
- Sublist: When L = (a1,a2,...an) for all i and j such that 1 <= i <= j <= n ( ai,ai+1...aj) is a sublist. L and all empty list are sublists of L.
- prefix: a sublist that begins with the first node of the list. Empty list is a prefix of any list.
- suffix: a sublist that ends with the last node of the list. Empty list is a suffix of any list.
- Node position: The index of the node in the list.
- head: first node.
- tail: the rest of the list or last node of the list.
# List vs Array
**Disadvantages of array**

- Size is fixed
- Needs a continuous memory segment
- Insertion is hard
- Deletion is hard

**Disadvantages of list**

- Complicated
- Nodes cannot be indexed directly
- Search is slow (linear search)
- Node needs more memory because the address of the next node has to be stored too.

# Linked List
## Definition
Is a data structure, in which each node contains the address of another node of the same type.
## Type
- Single linked list
- Ordered linked list
- Linked list with sentinel nodes.
- Doubly linked list
## Feature of single linked list
- Each node contains the address of the next node
- The address of the first node is in Head.
- Head has no content.
- Last node points to nil.
- In empty list head is nil.

## Sentinel nodes
additional nodes at the beginning and at the end that sore no value. The have a technical role to handle the exceptional case. ( insert there is no node if the list is empty or there is no node after the last one)
**advatage**
- insert/delete is simpler and faster
**disadvantage**
- extra storage, more complicated traversal

## Double linked list
- Each node contains the address of the next node and the previous node
- The end is specified by the next of the last node which is nil
- The front is specified by the previous of the first node which is nil
- Head contains the address of the first node
- End contains the address of the last node.

**differences compare to single linked list**
- traversal: no different
- search: when have some information of the location of the sougth node. doubly linked list may be useful
- deletion/insertion: is usefull as the neighbours can be accessed directly.