The Roadmap
===============

> Man, I really got my work cut out for me. -- me

I imagine 3 major phases of blacklight:

- **bianca**  - blacklight core, version 1.x
  - objects and delegation
  - concurrency
  - blocks
  - file and socket IO
  - integer, utf-8 character, float, byte, and word types
  - text, list, block, object, queue, and stack structures 
- **azzurra** - blacklight on steroids, version 2.x
  - first class objects
  - object persistence
  - more powerful IO
  - network aware
  - stdlib
- **nera**    - blacklight *la massima*, version 3.x
  - port to C or LLVM bytecode
    - reimplement slices, utf-8 code points, reactor/threading & scheduling, etc
    - benchmark arrays vs linked-lists for stacks, queues, lists (vectors), etc
  - enhanced low level features
    - C-compatible FFI
  - implementation detail changes as informed by experience and suggestions collected from prior phases

Currently we're in the midst of a headlong rush to **bianca** to prove out the base concepts.
