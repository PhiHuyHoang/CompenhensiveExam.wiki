# Simple Sort with Change

*input:* Array A with N length
*output:* Array A sorted
```
for i = 1 to N-1 do:
	for j = i+1 to N do:
		if A[i] > A[j] then:
			Swap(A[i],A[j])
		end if
	end for
end for
```
# Minimum selection sort
```
for i = 1 to N-1 do:
	min = i
	for j = i+1 to N do:
		if A[min] > A[j] then:
			min = j
		end if
	end for
	Swap(A[i],A[min])
end for
```
# Bubble Sort
```
for i = N to 2:
	for j = 1 to i - 1:
		if A[j] > A[j+1] then:
			Swap(A[j],A[j+1]
		end if
	end for
end for
```
# Modified Bubble Sort
```
i = N
while i >= 2:
	Flag = 0
	for j = 1 to i - 1:
		if A[j] > A[j+1] then:
			Swap[A[j],A[j+1])
			Flag = j
		end if
	end for
	i = Flag
end while
```
# Insertion Sort
```
for i = 2 to N:
	j = i-1
	while (j >= 1) and(A[j] > A[j+1]):
		Swap(A[j],A[j+1])
		j = j - 1
	end while
end for
```
# Modified Insertion Sort
```
for i = 2 to N:
	j = i - 1
	Y = A[i]
	while(j>=1) and (A[j] > Y):
		A[j+1] = A[j]
		j = j-1
	end while
	A[j+1] = Y
end for
```
# Heap sort
## Definition
Binary heap is a nearly complete binary tree which satifies the heap ordering property.
- min-heap: the value of each node is greater than its parent, which the minimum value element at the root.
- max-heap: the value of each node is smaller than its parent, which the maximum value element at the root.
# Distribution sort
```
Function DS(A, B, N)
	for i = 1 to N:
		B[A[i].key] = A[i]
	end for
end function
```
# Counting Sort
```
Function CS(A,B, NumberOfItems, Range):
 C[] = 0, i = 1
 while i <= NumberOfItems:
	C[A[i].kex] = C[A[i].key] +1;
	i = i +1
end while
i = 2
while i <= Range:
	C[i] = C[i] + C[i-1];
	i = i + 1;
end while
i = NumberOfItems
while i >= 1:
	B[C[A[i].key]] = A[i]
	C[A[i].key] = C[A[i].key] - 1
end while
end function
```
# Radix Sort
```
Function RS(A,D)
	for i = 1 to D:
		{stable sort at the ith digit}
	end for
end function
```
**Radix sort is fast but much less flexible**
# Bucket Sort
# Shell Sort