## Solution
[My python solution](https://github.com/jmpasia-ghub/hackerthon-python-challenge/blob/main/solution_12.py)

## Objective
Today, we're delving into Inheritance. Check out the attached tutorial for learning materials and an instructional video.

## Task
You are given two classes, Person and Student, where Person is the base class and Student is the derived class. Completed code for Person and a declaration for Student are provided for you. Observe that Student inherits all the properties of Person.

Complete the Student class by writing the following:

A Student class constructor, which has  parameters:\
A string, _firstName_.\
A string, _lastName_.\
An integer, _idNumber_.\
An integer array (or vector) of test scores, _scores_.

A char __calculate()__ method that calculates a Student object's average and returns the grade character representative of their calculated average:

<img width="190" height="278" alt="image" src="https://github.com/user-attachments/assets/d2545232-43fe-4a31-8fe4-a40948a79021" />

## Input Format

The locked stub code in the editor reads the input and calls the Student class constructor with the necessary arguments. It also calls the calculate method which takes no arguments.

The first line contains _firstName_, _lastName, and _idNumber_, separated by a space. The second line contains the number of test scores. The third line of space-separated integers describes _scores_.

## Output Format

Output is handled by the locked stub code. Your output will be correct if your Student class constructor and calculate() method are properly implemented.

## Sample Input

Heraldo Memelli 8135627\
2\
100 80\
Sample Output

Name: Memelli, Heraldo\
ID: 8135627\
Grade: O\

## Explanation

This student had 2 scores to average: 100 and 80. The student's average grade is $\frac{100+80}{2} = 90$. An average grade of 90 corresponds to the letter grade _O_, so the __calculate()__ method should return the character 'O'.