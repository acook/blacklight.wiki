blacklight is not Forth
=======================

What are the major differences between blacklight and other concatenative languages like Forth?

While there are many underlying concepts that are similar there are differences at every level from implementation to syntax, in the same way that C and Pascal (two ALGOL-influenced languages) are district.

Commonalities
-------------

Let's start with what they have in common:

- The basic unit of syntax is a "word" which is any sequence of characters separated by whitespace.
- The core of the language is a stack machine and they post use "postfix" notation as a consequence.
- All "functions" take only the stack as a parameter and place their return values onto it.


Terminology
-----------

- In blacklight we talk of "operations" as builtin functions and "words" as their literal interpretation, Forth uses "words" to cover both of these concepts


Major Differences
-----------------

The most critical differences include:

- blacklight has no pointers as such and manages references for the programmer, while Forth allows the programmer to directly manage memory
- blacklight has a concrete concept of types, while Forth builds everything from "cells" of generic bytes (roughly equivalent to blacklight's "native integer" type)
- blacklight natively supports multithreading and its data structures are built for parallelizing tasks, some Forth implementations have threading [extensions](http://www.complang.tuwien.ac.at/forth/gforth/Docs-html/Threading-Words.html#Threading-Words) but it is much lower level
- blacklight supports theoretically unlimited processing stacks, Forth has one "the" stack plus a "return" stack
- blacklight's operations are finite, while Forth allows users to create their own "word" operations
- blacklight is much higher level than Forth and is therefore unsuitable for the embedded and system programming that is Forth's forte


Syntax
------

blacklight's syntax is somewhat in flux, but some current syntactic differences include: 

- blacklight uses single quotes for text strings (internally called CharVectors or `CV`)
- blacklight uses the `print` operation for much the same purpose as Forth's `.` "dot" word (but see below)
- blacklight uses `.`s to delimit WordVector (`WV`) literals (this will change to the `[]` pair in the near future)
- blacklight uses `@` to indicate the current-stack, while in Forth it means to "fetch" a number from an address
- blacklight uses the `()` pair to delimit vector literals, while the closest in Forth might be the `allot` word for allocating named cell offsets
- blacklight uses `;;` for start a comment and ends on a newline, while Forth uses the `()` pair to delimit comment start and end.