Insertion sort is a simple sorting algorithm that builds the final sorted array(or list) one item at a time by comparisons.  
The array is virtually split into a sorted and an unsorted part. Values from the unsorted part are picked and placed at the correct position in the sorted part.
It provides several advantages:
* Simple implementation;
* Efficient for (quite) small data sets, much like other quadratic (i.e.,O(n2)) sorting algorithms;
* More efficient in practice than most other simple quadratic algorithms such as selection sortor bubble sort;
* Adaptive, i.e., efficient for data sets that are already substantially sorted: the time complexity is O(kn) when each element in the input is no more than k places away from its sorted position
* Stable; i.e., does not change the relative order of elements with equal keys
* In-place; i.e., only requires a constant amount O(1) of additional memory space

Insertion Sort Algorithm 
To sort an array of size N in ascending order: 
Iterate from arr[1] to arr[N] over the array. 
Compare the current element (key) to its predecessor. 
If the key element is smaller than its predecessor, compare it to the elements before. Move the greater elements one position up to make space for the swapped element.

Big O Notation
Time Complexity: O(N^2) 
Auxiliary Space: O(1)
Insertion sort takes maximum time to sort if elements are sorted in reverse order. And it takes minimum time (Order of n) when elements are already sorted. 

