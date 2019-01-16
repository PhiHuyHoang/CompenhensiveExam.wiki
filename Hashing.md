# Idea
- Hashing table is the generalization of the array
- When we know the index of an array element - direct accessing take O(1) time
- Our goal is to implement a data structure that computes the index based on the key
- Insertion, search and deletion will be implemented in O(1) time
- The index is generated from the key
- All keys should be different
# Fundamentals
- The element to store is THashElement = Structure(key, content)
- K: Set of possible keys. Put n = |K|
- I: set of possible indices. Put m = |I| where I = {0...m-1) belong to N0.
- Hash function: h: K -> I. Maps keys to small integers (buckets).
- The elements are stored in an array (T) whose type is THashElement and its size depends on the index set.
# Example
![](https://github.com/PhiHuyHoang/CompenhensiveExam/blob/master/Hashing/hashfunctionexample.PNG)
# Direct addressing
- When the keys are from {0 ... m-1} and m is not too large. We can apply direct addressing.
- In this case the key is an index in T
- conditions:
- - Small key set
- - All keys should be different
- The conditions of direct addressing are rarely satisfied
- - The key set may be very large
- - THe key are not necessarily unique
# Hashing table
- The number of indices should be significantly less than the number of keys ( 10000 people and 3-digit indices)
- Instead of direct addressing use hashing tables
- Several keys may be mapped to the same index
- **advantage:** the hashing table uses less memory than direct addressing.
- **disadvantage:** since several keys may be mapped to the same index, collisions may take place.
# Ideal hashing function 
- The hashing function must be adapted to the task, no general optimum exists
- Rules of thumb:
- - Keys should be distributed uniformly
- - Avoid many collisions
- - Should be simple to compute
# Division method
- The hasing function is:
h(k) = k mod m ( k belong to Z)
- - Not recommended to use the powers of 2 or 10 for m because the result will depend on the last few digits
- - m should be prime
# Multiplication method
h(k) = [m.(k*A mod 1)]
- - Slower than division method
- - Value of m is not critical
# Universal hashing
- No matter how we choose the hasing function, it may always happen that some keys will hash to the same slot.
- Therefore we randomize the choice of the hashing function from a set of functions. Let U be the set of universe keys and H a collection of set hash functions mapping U into {0,1, ... m-1}. The H is called universal if for any x,y belnog U( x!= y)
- |{h belong H: h(x) = h(y)}| =|H| / m ( m is size of U )
# Collision of keys
- Collision is when the hash function maps 2 different keys to the same index.
- collisions keep at minimum but it is unavoidable.
# Solution to keep minimum collision
## Overflow area
- Put the colliding element to a special overflow area
## Separate Chaining
- Use data structure (such as linked list)
- Each hash table cell holds pointer to a linked list of records with same hash
- Collision: Insert item into linked list
- Find an item: compute hash value, find on linked list
## Open addressing
- When collision occurs, try alternative cells in the array until an empty cell is found.
- hi(X) = (Hash(X) + F(i)) mod TableSize
## Load factor analysis of linear Probing
- Load factor lamda λ = N/TableSize
- Fraction of empty cells = 1 - λ
- Keep λ <= 0.5
## Hierarchical method:
- For composite key -> components = hash functions 
- The keys, except for the last one point to hash tables from which we go on with further hashing.