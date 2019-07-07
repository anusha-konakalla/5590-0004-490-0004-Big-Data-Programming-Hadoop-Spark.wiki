M2-ICP2

TASK1: MERGE SORT

Merge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.
 
Divide the array into 2 parts of lengths n/2 and n – n/2, left and right respectively. 

Recursively sort the left half array and the right half array.(we've used mergsort function in the code to sort)

Merge the left half array and right half-array to get the full array sorted.(by merge function from the code)

Considered Array: [99, 5, 16, 3, 4, 11, 8, 12]

First, we divide the array into 2 parts. 
Left half: [99, 5, 16, 3]
Right half: [4, 11, 8, 12]
Then recursively sort the left and right halves. 

Recursively sorted left half: [3,5,16,99]

Recursively sorted right half: [4,8,11,12]

Finally, merge these 2 halves to create the final sorted array. 

Final merged and sorted array: [3,4,5,8,11,12,16,99]

The left and the right halves can always be sorted recursively using the same algorithm. 

In the above example, we are given 2 arrays [3,5,16,99] and [4,8,11,12]. We are supposed to merge these 2 arrays into a single sorted array. Let us place a pointer at the head of each array. We will depict the pointer by underlining the corresponding element where the pointer points to.

Final merged array = []

Left array: [3,5,16,99]

Right array: [4,8,11,12]

As can be seen, the pointer of the left array is at 3 and the pointer of the right array is at 4. We pick the smaller one and put it in the final merged array and move the corresponding pointer. After doing this, we will have the following state:

Final merged array = [3]

Left array: [5,16,99]

Right array: [4,8,11,12]

Here the pointers are now at 5 and 4 respectively. We again do what we did above – pick the smaller one and put it in the final merged array and move the corresponding pointer. We will get the following:

Final merged array = [3,4]

Left array: [5,16,99]

Right array: [8,11,12]

We repeat this again to get:

Final merged array = [3,4,5,8]

Left array: [11,12,16]

Right array: [99]


Final merged array = [3,4,5,8,11,12,16,99]

Left array: []

Right array: []

CODE & OUTPUT:
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP2/MERGESORT.png)

TASK2: BREADTH FIRST SEARCH: To Implement Breadth First Search in Graph in Apache Spark

BFS is a traversing algorithm where you should start traversing from a selected node (source or starting node) and traverse the graph layer wise thus exploring the neighbour nodes (nodes which are directly connected to source node). You must then move towards the next-level neighbour nodes.

As the name BFS suggests, you are required to traverse the graph breadthwise as follows:

First move horizontally and visit all the nodes of the current layer and Move to the next layer


Whenever we first visit any vertex, we enqueue it. At the start, we enqueue the source vertex because that's always the first vertex we visit. To decide which vertex to visit next, we choose the vertex that has been in the queue the longest and remove it from the queue—in other words, we use the vertex that's returned from dequeue()


OUTPUT:
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP2/BFS.png)