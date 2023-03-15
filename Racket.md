Racket is a general purpose, multi-paradigm programming language and a multi-platform distribution that includes the Racket language, compiler, large standard library, IDE, development tools, and a set of additional languages.

These languages include "Typed Racket" (A sister language),  Swindle, FrTime, Lazy Racket and several other languages.

The Racket language is a modern dialect of Lisp and a descendant of Scheme. It is designed as a platform for programming language design and implementation. In addition to the core Racket language, Racket is also used to refer to the family of programming languages and set of tools supporting development on and with Racket. Racket is also used for scripting, computer science education, and research.

The platform distribution is free and open-source software distributed under the Apache 2.0 and MIT licenses. Extensions and packages written by the community may be uploaded to Racket's package catalog.

[Source](https://en.wikipedia.org/wiki/Racket_(programming_language))

# Syntax and Semantics

The syntax of a Racket program is defined by

a read pass that processes a character stream into a [syntax object](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._syntax._object%29); and

an expand pass that processes a syntax object to produce one that is fully parsed.

For details on the [read](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._read%29) pass, see [The Reader](https://docs.racket-lang.org/reference/reader.html). Source code is normally read in [read-syntax](https://docs.racket-lang.org/reference/Reading.html#%28def._%28%28quote._~23~25kernel%29._read-syntax%29%29) mode, which produces a [syntax object](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._syntax._object%29).

The [expand](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._expand%29) pass recursively processes a [syntax object](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._syntax._object%29) to produce a complete [parse](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._parse%29) of the program. [Binding](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._binding%29) information in a [syntax object](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._syntax._object%29) drives the [expansion](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._expansion%29) process, and when the [expansion](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._expansion%29) process encounters a [binding](https://docs.racket-lang.org/reference/syntax-model.html#%28tech._binding%29) form, it extends syntax objects for sub-expressions with new binding information.

# Data Structures 


# Supported Paradigms


# Under The Hood


# Personal opinions
