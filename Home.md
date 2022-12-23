# Insertion sort

Insertion sort is a simple sorting algorithm that builds the final sorted array(or list) one item at a time by comparisons.  
The array is virtually split into a sorted and an unsorted part. Values from the unsorted part are picked and placed at the correct position in the sorted part.
It provides several advantages:
* Simple implementation;
* Efficient for (quite) small data sets, much like other quadratic (i.e.,O(n2)) sorting algorithms;
* More efficient in practice than most other simple quadratic algorithms such as selection sortor bubble sort;
* Adaptive, i.e., efficient for data sets that are already substantially sorted: the time complexity is O(kn) when each element in the input is no more than k places away from its sorted position;
* Stable; i.e., does not change the relative order of elements with equal keys;
* In-place; i.e., only requires a constant amount O(1) of additional memory space.

## Algorithm 

The simple steps of achieving the insertion sort are listed as follows:

* Step 1 - If the element is the first element, assume that it is already sorted. Return 1.
* Step 2 - Pick the next element, and store it separately in a key.
* Step 3 - Now, compare the key with all elements in the sorted array.
* Step 4 - If the element in the sorted array is smaller than the current element, then move to the next element. Else, shift greater elements in the array towards the right.
* Step 5 - Insert the value.
* Step 6 - Repeat until the array is sorted.

## Time Complexity

* Best Case

It occurs when there is no sorting required, i.e. the array is already sorted. The best-case time complexity of insertion sort is O(n).
* Average Case

It occurs when the array elements are in jumbled order that is not properly ascending and not properly descending. The average case time complexity of insertion sort is O(n^2).
* Worst Case

It occurs when the array elements are required to be sorted in reverse order. That means suppose you have to sort the array elements in ascending order, but its elements are in descending order. The worst-case time complexity of insertion sort is O(n^2).

## Auxiliary Space

The space complexity of insertion sort is O(1). It is because, in insertion sort, an extra variable is required for swapping.

## Implementation in Java

'''

 public class InsertionSort {
	void sort(int arr[])
	{
		int n = arr.length;
		for (int i = 1; i < n; ++i) {
			int key = arr[i];
			int j = i - 1;

			/* Move elements of arr[0..i-1], that are
			greater than key, to one position ahead
			of their current position */
			while (j >= 0 && arr[j] > key) {
				arr[j + 1] = arr[j];
				j = j - 1;
			}
			arr[j + 1] = key;
		}
	}

	/* A utility function to print array of size n*/
	static void printArray(int arr[])
	{
		int n = arr.length;
		for (int i = 0; i < n; ++i)
			System.out.print(arr[i] + " ");

		System.out.println();
	}

	// Driver method
	public static void main(String args[])
	{
		int arr[] = { 12, 11, 13, 5, 6 };

		InsertionSort ob = new InsertionSort();
		ob.sort(arr);

		printArray(arr);
	}
 }

'''

Output:
5 6 11 12 13

## Visual representation

[visual representation (press the button /Insertion Sort/)](https://www.cs.usfca.edu/~galles/visualization/ComparisonSort.html)


![Insertion-sort-example](https://user-images.githubusercontent.com/116731316/209329777-541999ed-029c-4fd8-b4b7-a2a09c0cd35f.png)









