Racket is a general purpose, multi-paradigm programming language and a multi-platform distribution that includes the Racket language, compiler, large standard library, IDE, development tools, and a set of additional languages.

These languages include "Typed Racket" (A sister language),  Swindle, FrTime, Lazy Racket and several other languages.

The Racket language is a modern dialect of Lisp and a descendant of Scheme. It is designed as a platform for programming language design and implementation. In addition to the core Racket language, Racket is also used to refer to the family of programming languages and set of tools supporting development on and with Racket. Racket is also used for scripting, computer science education, and research.

The platform distribution is free and open-source software distributed under the Apache 2.0 and MIT licenses. Extensions and packages written by the community may be uploaded to Racket's package catalog.

[Source](https://en.wikipedia.org/wiki/Racket_(programming_language))

# Syntax and Semantics

The syntax of a Racket program is defined by

* A read pass that processes a character stream into a syntax object 

* An expand pass that processes a syntax object to produce one that is fully parsed.

The expand pass recursively processes a syntax object to produce a complete parse of the program. Binding information in a syntax object drives the expansion process, and when the expansion process encounters a binding form, it extends syntax objects for sub-expressions with new binding information.

## Lambda

A lambda expression creates a function. In the simplest case, a lambda expression has the form
```
(lambda (arg-id ...)
body ...+)
```
A lambda with n arg-ids accept n arguments.

```
> ((lambda (x) x) 1) 
1
> ((lambda (x y) (+ x y)) 1 2)
3
> ((lambda (x y) (+ x y)) 1) 1)
arity mismatch;
the expected number of arguments does not match the given
number
  expected: 2
  given: 1
```

## Iteration

The "for" family of syntactic forms support iteration over sequences. Lists, vectors, strings, byte strings, input ports, and hash tables can all be used as sequences, and constructors like in-range offer even more kinds of sequences.

Variants of for accumulate iteration results in different ways, but they all have the same syntactic shape.

The syntax for "for" is

```
(for ([id sequence-expr] ...)
body ...+)
```

A for loop iterates through the sequence produced by the sequence-expr. For each element of the sequence, for binds the element to id, and then it evaluates the body for side effects.

## Equality

Racket supports two generic equality predicates, _eq?_ and _equal?_. The _equal?_ predicate follows the Racket semantics, extended to work with symbolic values. In particular, two values are _equal?_ only when they are _eq?_, unless a more permissive notion of _equal?_ is specified for a particular datatype.

Some examples are given below

```
> (equal? 1 #t)
#f
> (equal? 1 1.0)
#t
> (equal? (list 1) (list 1.0))
#t
> (equal? (box 1) (box 1))
#t
> (equal? (list (box 1)) (list (box 1)))
#t
> (define-symbolic n integer?)
> (equal? n 1)
(= 1 n)
> (equal? (box n) (box 1))
(= 1 n)
> (define-symbolic f g (~> integer? integer?))
> (equal? f g) 
#f
> (eq? 1 #t)
#f
> (eq? 1 1.0)                ; equal? transparent solvable values.
#t
> (eq? (list 1) (list 1.0))  ; Transparent immutable values with eq? contents.
#t
> (eq? (box 1) (box 1))      ; But boxes are mutable, so eq? follows Racket,
#f
> (eq? (list (box 1)) (list (box 1)))
#f
> (define-symbolic n integer?)
> (eq? n 1)
(= 1 n)
> (eq? (box n) (box 1))
#f
> (define-symbolic f g (~> integer? integer?))
> (eq? f g)                  ; and procedures are opaque, so eq? follows Racket.
#f
> (eq? f f)
#t
```

## Arithmetic

Most Racket numeric operations work on any kind of number.

```
procedure(+ z ...) → number?
z : number?
```

Returns the sum of the zs.
Examples:
```
> (+ 1 2)
3
> (+ 1.0 2+3i 5)
8.0+3.0i
> (+)
0
```

***

```
procedure(- z ...) → number?
z : number?
```

Returns the difference of the zs.
Examples:
```
> (- 5 3.0)
2.0
> (- 1)
-1
> (- 2+7i 1 3)
-2+7i
```

***

```
procedure(* z ...) → number?
z : number?
```

Returns the product of the zs.
Examples:
```
> (* 2 3)
6
> (* 8.0 9)
72.0
> (* 1+2i 3+4i)
-5+10i
```
***

```
procedure(/ z ...) → number?
z : number?
```

Returns the divided value of the zs.
Examples:
```
> (/ 3 4)
3/4
> (/ 81 3 3)
9
> (/ 10.0)
0.1
> (/ 1+2i 3+4i)
11/25+2/25i
```

***

```
procedure(quotient z w) → number?
z : number?
```

Returns the the quotient when you divide z/w

***

```
procedure(remainder z w) → number?
z : number?
w : number?

procedure(modulo z w) → number?
z : number?
w : number?
```

Returns the the remainder when you divide z/w

***

```
procedure(max z ...) → number?
z : number?
```

Returns the the maximum value

***

```
procedure(min z ...) → number?
z : number?
```

Returns the the quotient when you divide z/w
***

# Data Structures 

Two of the biggest data structures are pairs and lists. A pair combines exactly two values. The first value is accessed with the car procedure, and the second value is accessed with the cdr procedure. Pairs are not mutable .

A list is recursively defined: it is either the constant null, or it is a pair whose second value is a list.
A list can be used as a single-valued sequence. The elements of the list serve as elements of the sequence. See also in-list.

## Pairs

```
(pair? v) → boolean?
v : any/c
```
Returns #t if v is a pair, #f otherwise.

***

```
(cons a d) → pair?
a : any/c
d : any/c
```

Returns a newly allocated pair whose first element is a and second element is d.

***

```
(car p) → any/c
p : pair?
```

Returns the first element of the pair p.

```
(cdr p) → any/c
p : pair?
```
Returns the second element of the pair p.

## List

```
(list? v) → boolean?
v : any/c
```

Returns #t if v is a list: either the empty list, or a pair whose second element is a list. This procedure effectively takes constant time due to internal caching (so that any necessary traversals of pairs can in principle count as an extra cost of allocating the pairs).

***

```
(list v) → list?
v : any/c
```
Returns a newly allocated list containing the vs as its elements.

***
```
(length lst) → exact-nonnegative-integer?
lst : list?
```
Returns the number of elements in lst. This function takes time proportional to that length.

***

```
(reverse lst) → list?
lst : list?
```
Returns a list that has the same elements as lst, but in reverse order.
This function takes time proportional to the length of lst.

# Supported Paradigms

Racket is a general purpose, multi-paradigm programming language. Some of the most popular paradigms supported by racket are:
* Object Oriented Paradigm

* Functional Programming Paradigm

* Reflective Programming Paradigm

* Modular Programming Paradigm

## Object Oriented Paradigm

Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data and code. The data is in the form of fields (often known as attributes or properties), and the code is in the form of procedures (often known as methods).

A common feature of objects is that procedures (or methods) are attached to them and can access and modify the object's data fields. In this brand of OOP, there is usually a special name such as this or self used to refer to the current object. In OOP, computer programs are designed by making them out of objects that interact with one another. OOP languages are diverse, but the most popular ones are class-based, meaning that objects are instances of classes.

[Source](https://en.wikipedia.org/wiki/Object-oriented_programming)

## Functional Programming Paradigm

Functional programming is a programming paradigm where programs are constructed by applying and composing [functions]. It is a declarative programming paradigm in which function definitions are trees of expressions that map values to other values, rather than a sequence of imperative statements which update the running state of the program.

In functional programming, functions are treated as first-class citizens, meaning that they can be bound to names (including local), passed as arguments, and returned from other functions, just as any other data type can. This allows programs to be written in a declarative style, where small functions are combined in a modular manner.

[Source](https://en.wikipedia.org/wiki/Functional_programming)

## Reflective Programming Paradigm

Reflective programming or reflection is the ability of a process to examine, introspect, and modify its own structure and behavior.

[Source](https://en.wikipedia.org/wiki/Reflective_programming)

## Modular Programming Paradigm

Modular programming is a software design technique that emphasizes separating the functionality of a program into independent, interchangeable modules, such that each contains everything necessary to execute only one aspect of the desired functionality.

[Source](https://en.wikipedia.org/wiki/Modular_programming)

# Under The Hood
## Code Expansion

Expansion recursively processes a syntax object in a particular phase level, starting with phase level 0. Bindings from the syntax object’s lexical information drive the expansion process, and cause new bindings to be introduced for the lexical information of sub-expressions.

## Compilation
Before expanded code is evaluated, it is first compiled. A compiled form has essentially the same information as the corresponding expanded form, though the internal representation naturally dispenses with identifiers for syntactic forms and local bindings. One significant difference is that a compiled form is almost entirely opaque, so the information that it contains cannot be accessed directly (which is why some identifiers can be dropped). At the same time, a compiled form can be marshaled to and from a byte string, so it is suitable for saving and re-loading code.

Although individual read, expand, compile, and evaluate operations are available, the operations are often combined automatically. For example, the eval procedure takes a syntax object and expands it, compiles it, and evaluates it.

# Personal opinions

Overall, racket is not a beginner friendly language. I would not recommend beginner programmers to start with racket. Also, it is not used in the industry as much as some other languages (Java, JavaScript Python), so I would advice beginners to start with those languages as they are easy to learn.

In my experience with Racket in the assignments, I have found out to be a beautiful language. Yes, there are a lot of parenthesis being used and sometimes that might get frustrating. But once you get over the hurdle of using the parenthesis in the right way, it becomes a lot easier.

Another reason why I enjoyed Racket was that it was different from other languages that I was used to and forced me to get out of my comfort zone. This was a challenging language, and a rewarding one as well.

One thing I disliked about Racket is the unintuitive arithmetic. A person would expect something such as simple addition to be 1+1, but in racket it is (+ 1 1). It took several hours for me to get used to writing arithmetic like this. Another thing I didnt like is the different ways to call a method. For example, if you want to call a print statement in Java/Python, it would be something along the lines of print(<message>), but in racket it is (print <message>). It is a small thing, but for someone who was used to opening the parenthesis after the function name, it took some time to start opening it before every function.

Racket also does not have a lot of resources online (compared to other bigger languages), which caused another interesting challenge of figuring it out as I write the program.

![image](https://user-images.githubusercontent.com/97616336/225485910-5c143dde-59e3-48d4-9365-34d4b4af6f99.png)

[Source for image](https://www.reddit.com/r/ProgrammerHumor/comments/z7fro5/me_explaining_what_i_learned_on_the_first_day_of/)



[Source for data](https://docs.racket-lang.org/)