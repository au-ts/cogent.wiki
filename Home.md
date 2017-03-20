Welcome to the Cogent wiki!

## What is Cogent?

Cogent is a restricted, polymorphic, higher-order and purely functional language with linear types and without the need for a trusted runtime or garbage collector.

In the context of Cogent, the adjectives above, mean the following:
* _restricted_: Cogent is not a general-purpose language. It omits certain features that one might come to expect from a programming language. For instance, Cogent doesn’t support general recursion.
* _polymorphic_: Parametrically. This is similar to templates in C++ or generics in Rust.
* _higher-order_: Functions are values --- they can be function arguments.
* _purely functional_: Functional in the sense of functional programming paradigm. Cogent is stateless, and the result of a function is deterministically defined by the arguments to the function (just like mathematical functions).
* _linear types_: As a means to control references, every linear object (roughly equivalent to heap-allocated object) can be referenced exactly once.
* _trusted runtime_: Cogent compiler generates C code, so the trusted component is limited to the C runtime system.
* _garbage collector_: Since Cogent compiler generates C code, we would manage memory manually, like we do in any C program.
