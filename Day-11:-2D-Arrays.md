## Solution
[My solution in python](https://github.com/jmpasia-ghub/hackerthon-python-challenge/blob/main/solution_11.py)

## Objective
We are building on our knowledge of arrays by adding another dimension. Check out the [Tutorial](https://www.hackerrank.com/challenges/30-2d-arrays/tutorial) tab for learning materials and an instructional video.

## Context
Given a  2D Array, :

1 1 1 0 0 0  
0 1 0 0 0 0  
1 1 1 0 0 0  
0 0 0 0 0 0  
0 0 0 0 0 0  
0 0 0 0 0 0  

We define an hourglass in  to be a subset of values with indices falling in this pattern in __A__'s graphical representation:

a b c  
&ensp; d &ensp;  
e f g  
There are 16 hourglasses in __A__, and an hourglass sum is the sum of an hourglass' values.

## Task
Calculate the hourglass sum for every hourglass in __A__, then print the maximum hourglass sum.

## Example

In the array shown above, the maximum hourglass sum is 7 for the hourglass in the top left corner.

## Input Format

There are 6 lines of input, where each line contains  space-separated integers that describe the 2D Array __A__.


## Output Format

Print the maximum hourglass sum in __A__ .

## Sample Input

1 1 1 0 0 0  
0 1 0 0 0 0  
1 1 1 0 0 0  
0 0 2 4 4 0  
0 0 0 2 0 0  
0 0 1 2 4 0  

## Sample Output

19