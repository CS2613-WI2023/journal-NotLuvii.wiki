ATLAB (an abbreviation of "MATrix LABoratory) is a proprietary multi-paradigm programming language and numeric computing environment developed by MathWorks. MATLAB allows matrix manipulations, plotting of functions and data, implementation of algorithms, creation of user interfaces, and interfacing with programs written in other languages.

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

Indexing is one-based, which is the usual convention for matrices in mathematics, unlike zero-based indexing commonly used in other programming languages such as C, C++, and Java.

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

# Data Structures 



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


# Personal opinions

I always wondered what MatLab meant, and brushed it off as being another language name. While writing this journal, I learnt that it stood for MATrix LABoratory, and it made much more sense.
