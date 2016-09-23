Welcome to the blacklight wiki!

Documentation
=============

- [[Operations]] are the building blocks of a blacklight program.
- Operations [Cheatsheet](https://docs.google.com/spreadsheets/d/1Kz5zFMtGjBrdEHrHySFmB5UttQ6lXcKM6C-2iz5VDiM)
- [[Meet the Stacks]] - An introduction to the stacks in blacklight.

Development
===========

- Report bugs on [Github Issues](https://github.com/acook/blacklight/issues/new).
- [[The Roadmap]] is right here on the Wiki.
- [The Trello Board](https://trello.com/b/vygKBL4j/blacklight) tracks progress.
- If you want to contribute, check out the [Contributor Agreement and other contributing info](https://github.com/acook/blacklight/blob/master/CONTRIBUTING.markdown).

BLVM: blacklight as a Virtual Machine
=====================================

The `blacklight` Virtual Machine is a type-safe high-level stack-based abstract computing machine with concurrency and prototype primitives.

The BLVM is not decended from any other VM specification yet has some superficial similarities to the [Java Virtual Machine](https://en.wikipedia.org/wiki/Java_virtual_machine) and the [BEAM VM](https://en.wikipedia.org/wiki/Erlang_(programming_language)) due to having some common goals.

BLPL: blacklight as a Programming Language
==========================================

`blacklight` at its core is a virtual machine and the *blacklight Programming Language* is like the assembly language for that virtual machine that mirrors the underlying semantics and instructions as closely as possible. 

Used standalone it is very similar to concatenative languages like [Factor](http://factorcode.org/), [Postscript](https://en.wikipedia.org/wiki/PostScript), and most notably [Forth](https://en.wikipedia.org/wiki/Forth_(programming_language)).

[Click here for more information about BLPL.](https://github.com/acook/blacklight/wiki/BLPL)

