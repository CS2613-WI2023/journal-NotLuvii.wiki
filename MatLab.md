MATLAB (an abbreviation of "MATrix LABoratory) is a proprietary multi-paradigm programming language and numeric computing environment developed by MathWorks. MATLAB allows matrix manipulations, plotting of functions and data, implementation of algorithms, creation of user interfaces, and interfacing with programs written in other languages.

# Syntax and Semantics

MATLAB environment behaves like a super-complex calculator. You can enter commands at the >> command prompt. MATLAB is an interpreted environment. In other words, you give a command and MATLAB executes it right away.

```
>> 5+5
```

If you press Enter, the result of the given question will be

```
>>> ans = 10
```

Here are a few more examples

```
>>
>> sin(pi/2)
>> ans = 1
>> 
>> 890*90
>> ans = 80100
>>
>> 8^9
>> ans = 134217728
>>
>> 9/0
>> ans = Inf
>>
```

## Variables

Variables are defined using the assignment operator, =. MATLAB is a weakly typed programming language because types are implicitly converted. Variables can be assigned without declaring their type, except if they are to be treated as symbolic objects, and their type can change. Values can come from constants, from computation involving values of other variables, or from the output of a function.

```
>> x = 17
x =
 17

>> x = 'hat'
x =
hat

>> x = [3*4, pi/2]
x =
   12.0000    1.5708

>> y = 3*sin(x)
y =
   -1.6097    3.0000
```
![image](https://user-images.githubusercontent.com/97616336/230093738-8c6d5269-ba62-43eb-997e-64e141ddb5f9.png)



## Functions

A function [y1,...,yN] = myfun(x1,...,xM) declares a function named myfun that accepts inputs x1,...,xM and returns outputs y1,...,yN. This declaration statement must be the first executable line of the function. Valid function names begin with an alphabetic character, and can contain letters, numbers, or underscores.

```
function ave = calculateAverage(x)
    ave = sum(x(:))/numel(x); 
end

z = 1:99;
ave = calculateAverage(z)
>>ave = 50
```
Here are a few more examples where Functions are used in various different ways

```
% Compute the value of the integrand at 2*pi/3.
x = 2*pi/3;
y = myIntegrand(x)

% Compute the area under the curve from 0 to pi.
xmin = 0;
xmax = pi;
f = @myIntegrand;
a = integral(f,xmin,xmax)

function y = myIntegrand(x)
    y = sin(x).^3;
end
```

```
>> y =
>>
>>  0.6495
>>
>>
>> a =
>>
>>  1.3333
```

```
function [m,s] = stat(x)
    n = length(x);
    m = sum(x)/n;
    s = sqrt(sum((x-m).^2/n));
end
```

```
values = [12.7, 45.4, 98.9, 26.6, 53.1];
[ave,stdev] = stat(values)
ave =
   47.3400
stdev =
   29.4124
```

[Source](https://www.mathworks.com/help/matlab/ref/function.html)

## Loops

With loop control statements, you can repeatedly execute a block of code. There are two types of loops:

For statements loop a specific number of times, and keep track of each iteration with an incrementing index variable.

For example, pre allocate a 10-element vector, and calculate five values:

```
x = ones(1,10);
for n = 2:6
    x(n) = 2 * x(n - 1);
end
```

***

While statements loop as long as a condition remains true.

For example, find the first integer n for which factorial(n) is a 100-digit number:

```
n = 1;
nFactorial = 1;
while nFactorial < 1e100
    n = n + 1;
    nFactorial = nFactorial * n;
end
```

[Source](https://www.mathworks.com/help/matlab/matlab_prog/loop-control-statements.html)

# Data Structures 

MatLab is based on the concept of arrays. This allows for easy manipulation of arrays. Arrays can either be one dimensional (1D) or two dimensional (2D).

A vector is a one dimensional (1D) array and a matrix is a two dimensional (2D) array. Indexing is one-based (which means that The starting index of an array in MatLab is 1), which is the usual convention for matrices in mathematics, unlike zero-based indexing commonly used in other programming languages such as C, C++, and Java.

## Vectors and Matrices

A simple array can be defined using the colon syntax: initial:increment:terminator.

```
array = 1:2:9
array =
 1 3 5 7 9
```

Here, a variable named array is defined which consists of the values 1, 3, 5, 7, and 9. The array starts at 1 (the initial value), increments with each step from the previous value by 2 (the increment value), and stops once it reaches, or is about to exceed 9 (the terminator value).

The increment value can actually be left out of this syntax (along with one of the colons), to use a default value of 1.

```
array = 1:5
array =
 1 2 3 4 5
```

Matrices can be defined by separating the elements of a row with blank space or comma and using a semicolon to separate the rows. The list of elements should be surrounded by square brackets []. Parentheses () are used to access elements and subarrays (they are also used to denote a function argument list).

```
>> A = [16, 3, 2, 13  ; 5, 10, 11, 8 ; 9, 6, 7, 12 ; 4, 15, 14, 1]
A =
 16  3  2 13
  5 10 11  8
  9  6  7 12
  4 15 14  1

>> A(2,3)
ans =
 11
```

A square identity matrix of size n can be generated using the function eye, and matrices of any size with zeros or ones can be generated with the functions zeros and ones, respectively.

```
>> eye(3,3)
ans =
 1 0 0
 0 1 0
 0 0 1

>> zeros(2,3)
ans =
 0 0 0
 0 0 0

>> ones(2,3)
ans =
 1 1 1
 1 1 1
```

Transposing a vector or a matrix is done either by the function transpose or by adding dot-prime after the matrix (without the dot, prime will perform conjugate transpose for complex arrays)

```
>> A = [1 ; 2],  B = A.', C = transpose(A)
A =
     1
     2
B =
     1     2
C =
     1     2

>> D = [0, 3 ; 1, 5], D.'
D =
     0     3
     1     5
ans =
     0     1
     3     5
```

[Source](https://en.wikipedia.org/wiki/MATLAB#)


# Supported Paradigms

MatLab is a multi-paradigm programming language. Some of the most popular paradigms supported by MatLab are:
* Object Oriented Paradigm

* Functional Programming Paradigm

* Imperative Programming Paradigm

* Procedural Programming Paradigm

## Object Oriented Paradigm

Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data and code. The data is in the form of fields (often known as attributes or properties), and the code is in the form of procedures (often known as methods).

A common feature of objects is that procedures (or methods) are attached to them and can access and modify the object's data fields. In this brand of OOP, there is usually a special name such as this or self used to refer to the current object. In OOP, computer programs are designed by making them out of objects that interact with one another. OOP languages are diverse, but the most popular ones are class-based, meaning that objects are instances of classes.

[Source](https://en.wikipedia.org/wiki/Object-oriented_programming)

## Functional Programming Paradigm

Functional programming is a programming paradigm where programs are constructed by applying and composing [functions]. It is a declarative programming paradigm in which function definitions are trees of expressions that map values to other values, rather than a sequence of imperative statements which update the running state of the program.

In functional programming, functions are treated as first-class citizens, meaning that they can be bound to names (including local), passed as arguments, and returned from other functions, just as any other data type can. This allows programs to be written in a declarative style, where small functions are combined in a modular manner.

[Source](https://en.wikipedia.org/wiki/Functional_programming)

## Imperative Programming Paradigm

Imperative programming is a programming paradigm that uses statements that change a program's state. An imperative program consists of commands for the computer to perform. Imperative programming focuses on describing how a program operates step by step, rather than on high-level descriptions of its expected results.

[Source](https://en.wikipedia.org/wiki/Imperative_programming)

## Procedural Programming Paradigm

Procedural programming is a programming paradigm, derived from imperative programming based on the concept of the procedure call. Procedures are a type of routine or subroutine that simply contains a series of computational steps to be carried out. Any given procedure might be called at any point during a program's execution, including by other procedures or itself.

[Source](https://en.wikipedia.org/wiki/Procedural_programming)

# Under The Hood

When compilation starts, C and C++ code is generated from MATLAB code for a variety of hardware platforms, from desktop systems to embedded hardware. It supports most of the MATLAB language and a wide range of toolboxes. 

You can integrate the generated code into your projects as source code, static libraries, or dynamic libraries. The generated code is readable and portable. You can combine it with key parts of your existing C and C++ code and libraries. You can also package the generated code as a MEX-function for use in MATLAB.

# Personal opinions

I always wondered what MatLab meant, and brushed it off as being another language name. While writing this journal, I learnt that it stood for MATrix LABoratory, and it made much more sense.

I would say MatLab is a beginner friendly language, but I would not recommend beginners to start with it. Since MatLab is used for deep learning and machine learning, signal processing and communications, image and video processing etc, it can be daunting for someone who has no experience with previous languages. It may sound exciting for someone new, but it is cruical to know the basics with other easier languages (For example python).

In my experience with MatLab in the assignments, I have formed some mixed opinions. 

Overall, I would not say I hate the language, but I do find some things annoying. One of them being, the need for an "end" statement at the end of a function. It may be a small change, but I often forget to write "end", and end up debugging it for quite some time. It's the same as missing a semicolon in other languages. Another one being array index starting from 1. Every other language starts it's array index from 0. The change is small, but it is really annoying. It is also inefficient if you dont vectorize, and at times, it is really slow.

There are some things I did like about the language as well. The biggest one being that coding can be done really fast. For example, if a CSV file needs to be read in Java, it will take a whole function and import libraries to scan files. In MatLab, it can be done easily by csvread('fileName');. Since the biggest bottleneck is the compilation time, most of the components are already present to make coding as fast as possible.

MatLab also does not have a lot of resources online (compared to other bigger languages), which caused interesting challenges while doing my assignments, but thankfully the MatLab website has more than enough documentation.

![image](https://user-images.githubusercontent.com/97616336/230111634-ff96ce08-7a32-47e8-bb4d-eafa636dd62c.png)

![image](https://user-images.githubusercontent.com/97616336/230111683-c640c5d1-edef-4d91-86f4-51beef161f86.png)


