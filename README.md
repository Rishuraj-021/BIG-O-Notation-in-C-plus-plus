# BIG-O-Notation-in-C-plus-plus
## Aim:

To study and analyze the concept of Big-O Notation for determining the time and space complexity of algorithms.

## Theory:

Big-O Notation is a mathematical representation used in algorithm analysis. It describes the upper bound of the growth rate of an algorithm’s time or space requirement as the input size increases.

Formal Definition:
If 
𝑓
(
𝑛
)
f(n) and 
𝑔
(
𝑛
)
g(n) are two functions, then

𝑓
(
𝑛
)
=
𝑂
(
𝑔
(
𝑛
)
)
f(n)=O(g(n))

if there exist constants 
𝑐
>
0
c>0 and 
𝑛
0
≥
0
n
0
	​

≥0 such that:

𝑓
(
𝑛
)
≤
𝑐
⋅
𝑔
(
𝑛
)
,
∀
𝑛
≥
𝑛
0
f(n)≤c⋅g(n),∀n≥n
0
	​


Why Big-O?

Provides a way to compare algorithms independent of hardware/software.

Focuses on the growth trend rather than exact execution time.

Helps to analyze the worst-case performance of an algorithm.

Common complexities:

O(1): Constant time (array access).

O(log n): Logarithmic time (binary search).

O(n): Linear time (linear search).

O(n log n): Linearithmic time (merge sort, quicksort).

O(n²): Quadratic time (bubble sort, insertion sort).

O(2ⁿ): Exponential time (recursive brute force).

## Algorithm (Steps to Analyze Big-O):

Identify the basic operations in the algorithm (comparisons, assignments, etc.).

Count the number of times these operations are executed as a function of input size 
𝑛
n.

Find the dominant term (highest order term) in the expression.

Ignore constants and lower-order terms.

Express the final result using Big-O notation.

Example:

For a loop running for(i=0; i<n; i++) → operations = n → complexity = O(n).

For nested loops for(i=0; i<n; i++) for(j=0; j<n; j++) → operations = n × n = n² → complexity = O(n²).

## Conclusion:

Big-O Notation is a fundamental tool in algorithm analysis. It provides a standardized way to express the efficiency of algorithms in terms of time and space complexity. By using Big-O, we can compare algorithms and choose the most efficient one for large input sizes.
