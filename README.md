Assignment: Sorting and Searching Algorithm Analysis
A. Project Overview

I wrote 2 sorting algorithms and one searchin algorithm:
Basic sorting algorithm: Bubble sort, time complexity is O(n^2)
Advansed sorting algorithm: Quick sort, time complexity is O(n*log(n))
Advanced searching algrithm: Binary search, time complexity is O(log(n))


B. Algorithm Descriptions

Bubble Sort: It traverses an array and compares each element with its neighbor to the right.
If the neighbor to the right is less than the current element, they are swapped. The array is traversed multiple times.
Because of this, the time complexity is O(n^2). This is because we have to traverse the array multiple times.

Quick Sort: Quick Sort operates on a divide-and-conquer strategy. We choose a pivot and rearrange
the array so that all elements less than the pivot are to the left of it, and all elements greater than the pivot are to the right. Thus, after
each partitioning, the pivot element ends up in its final position in the array. We then repeat this process recursively
for the left and right halves. On average, this algorithm divides the array in half at each level of recursion (giving log n levels),
and at each level we traverse n elements, giving a final complexity of O(n log n).

Binary Search: Binary search is only applicable to pre-sorted arrays. Its essence lies in the fact that we
constantly divide the search space in half. We take the middle element of the array and compare it to the target value. If the middle element
is greater than the target value, then the target value can only be found in the left half of the array. If it is less, then only in the right half.
As a result, at each step, we discard half of the remaining elements. This "division in half" is what allows us to find an element
very quickly: the number of search steps increases extremely slowly as the array grows, which corresponds to a logarithmic complexity of
O(log n).


C. Experimental Results

| Algorithm | Array Size | Input Type | Time (nanoseconds) |
| :--- | :--- | :--- | :--- |
| Bubble Sort | 1000 | Random | 3374700 |
| Quick Sort | 1000 | Random | 250300 |
| Binary Search | 1000 | Sorted | 3200 |


D. Screenshots 

1) Bubble sort: ![Результаты](Screenshots/BubbleSortResult.png)
2) Quick sort: ![Результаты](Screenshots/QuickSortResult.png)


E. Reflection

After I finished this assignment i understood the difference between bubble sort and quick sort. While bubble sort was 
easy to write and implement into my project, it lacks efficiensy. On the contrary quick sort is a bit ore complex 
algorithm that requiered some paicense and focus in order to firstly understand it and write it down. Althouth efficiency 
of quick sort algorithm is extremy high comparion to bubble sort.

Binary search was easy to implement because i already learned it in school. Binary search is super efficient algorithm 
that has time complexity of O(log(n)).
