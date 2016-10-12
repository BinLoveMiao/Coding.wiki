# Introduction
The two-pointer method is a very useful programming tick, and is widely used in optimization, sorting, searching, and array operations, such as:

- The partition operation in quicksort. Two pointers i and j are used, where i represents that all values before i are smaller than the pivot, and j represents all values after j are larger or equal.
- The swap operation. Two pointers i and j are used, standing for the current not-swapped indices in the array.

In the following, I will introduce some very interesting algorithms where two pointer is applied.

# Loop detection in an array
Given a singly linked list, how can you detect whether loop exists in the list using constant space?
The question is trivial if extra space is available. The two-pointer solution is sort of like a turtle-rabbit racing problem. We know that a traversal pointer cannot escape the loop once entering. So we put two pointers, a fast one as the rabbit, and a slow one as a turtle, and let them race in the list. If loop exists, they are destined to meet. Otherwise, the rabbit will first finish the racing.

    function loopDetect(ListNode head)
     // Get away from corner cases
     if(head == null || head.next == null) return false
     rabbit = head.next.next
     turtle = head.next
     while(rabbit.next != null && rabbit != turtle)
          rabbit = rabbit.next.next
          turtle = turtle.next
     if(rabbit.next == null) return false
     return true

An extension of the loopDetect would be finding the entry point of the loop, which is the Floyd algorithm, and can be found here: https://en.wikipedia.org/wiki/Cycle_detection#Tortoise_and_hare

# Sorted Matrix Search
Given a matrix of numbers, and they are sorted in each row and each column. Find a given value.

     1 2 3
     2 3 4
     3 4 5

We cannot directly find the well-defined two pointers. But this sort of question (including the next water container problem, and two-sum problem), which I define as two-dimension search problem (or probably can be extended to multi-dimension with more pointers), is extremely suitable for two pointer, one for each dimension.

A typical framework is:
Let i be the maximum value of the first dimension
Let j be the minimum value of the second dimension
Further the objective function f is monotonic for both dimensions. W.l.g., we say f increases with both i and j.
Then we traverse the searching space in the following way:

    if f(i, j) == V: Return V
    else if f(i, j) > V:
         --i // Decrease i will decrease f, so as to get closer to V
    else
         ++j // Increase i will increase f

For this question, we left i be the nRow - 1, and j be 0, and it naturally follows the above framework:

    function search(matrix[][], target)
    i = nRow - 1 // which is the maximum value of the row dimension
    j = 0 // which is the minimum value of the col dimension
    while(i >= 0 && j < nCol)
         // The function is now matrix[i][j]
         if(matrix[i][j] == target) return true
         else if(matrix[i][j] < target) ++j // Increase the function
         else --i // Decrease the function
    return false

The complexity of the algorithm is O(nCol + nRow).

# The maximum water container
Given an array of non-negative numbers, a[0], a[1], a[2], …, a[n-1], we now picture n vertical lines in the two-dimension space, each from (i, a[i]) to (i, 0), and we number them from 0, … n - 1 regarding to the x value. Every two lines, w.l.g., i and j (i < j), form a 2D water container with volume: min{a[i], a[j]} * (j - i) (we picture the x axis as the bottom, and the two lines as the barrels). The problem now requires to find the water container with the maximum volume given an array of numbers.

Still, this problem follows a 2D optimization problem.
Dimension 1 (d1): The distance between two indices i1 and i2, (i2 > i1)
Dimension 2 (d2): The minimum value between the numbers in i1 and i2. min{a[i1], a[i2]}

and the objective function is the volume of the water container, which is computed as follows:
f(d1, d2) = d1 * d2 (certainly f is a monotonic function regarding d1 and d2)

Initially, we let d1 to be the maximum, like what we normally do for the two-pointer problem,
which is i = 0, j = n - 1. We then search the optimal value by iteratively narrowing down d1, but while doing so, in order to keep promising track over the optimal value, we need to increase d2. Here is how we do so:

    Let i = 0, j = n - 1
    while(i < j)
         if(a[i] < a[j]) ++i
         else --j

Note that both ++i and —j narrow d1, and we choose ++i because a[j] is the larger value, and it is only possible to increase i to obtain an even larger value (if a[i + 1] > a[i]). Below is the complete pseudo code:

    function maximumWater(array[])
     i = 0
     j = array.length - 1
     result = 0
     while(i < j)
          result = max{result, min{array[i], array[j]} * (j - i)}
          if(array[i] < array[j]) ++i
          else --j
     return result

