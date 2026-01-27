# CSCI124-CH06-EXERCISES
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik
## CH06PE02 Instructions  
Write a value-returning function, `isVowel`, that returns the value **true** if a given character is a vowel and otherwise returns **false**.

For the input **E**, your output should look like the following: 
```
E is a vowel: 1
```

> When printing the value of a bool,  `true` will be displayed as **1** and `false` will be displayed as **0**. 

### CH06PE02 Test 1
**Input:**  
e    
**Output:**  
e is a vowel: 1   

### CH06PE02 Test 2
**Input:**  
X  
**Output:**  
X is a vowel: 0   
## CH06PE12 Instructions  
Write a program that takes, as input, five numbers and outputs the mean (average) and standard deviation of the numbers. If the numbers are _x&#8321;, x&#8322;, x&#8323;, x&#8324;, and x&#8325;_, then the mean is:  

_x = (x&#8321;+ x&#8322;+ x&#8323;+ x&#8324;+x&#8325;)/5_   

and the standard deviation is:  

_s = √(((x&#8321;-x)²+(x&#8322;-x)²+(x&#8323;-x)²+(x&#8324;-x)²+(x&#8325;-x)²)/5)_
 
Your program must contain at least the following functions: a function that calculates and returns the mean and a function that calculates the standard deviation.

> Format your output with `setprecision(2)` to ensure the proper number of decimals for testing!

### CH06PE12 Test 1
**Input:**  
1 2 3 4 5    
**Output:**  
The mean of the numbers is: 3.00  
The standard deviation of the numbers is: 1.41   

### CH06PE12 Test 2
**Input:**  
1 22 333 4444 55555    
**Output:**  
The mean of the numbers is: 12071.00  
The standard deviation of the numbers is: 21806.76  
## CH06PE24 Instructions  
Write a function named `digitCount` that takes as a parameter an integer (as a `long long` value) and returns the number of odd, even, and zero digits. Also, write a program to test your function.

An example of the program is shown below:
```text
Enter an integer: 111

The number of even digits: 0
The number of odd digits: 3
The number of zeros: 0
```
### CH06PE24 Test 1
**Input:**  
256     
**Output:**  
The number of even digits: 2  
The number of odd digits: 1  
The number of zeros: 0  

### CH06PE24 Test 2
**Input:**  
2026     
**Output:**  
The number of even digits: 4  
The number of odd digits: 0  
The number of zeros: 1  

## CH06PE32 Instructions  
Let *a* and *b* be integers such that either *a* or *b* is nonzero. The greatest common divisor, written *gcd(a, b)*, of *a* and *b* is the largest positive integer that divides both *a* and *b*. Your program must contain a function that takes as input two integers and returns the *gcd* of the integers.  

### CH06PE32 Test 1
**Input:**  
108 12     
**Output:**  
gcd(108, 12) = 12  

### CH06PE32 Test 2
**Input:**  
85 153      
**Output:**  
gcd(85, 153) = 17  
