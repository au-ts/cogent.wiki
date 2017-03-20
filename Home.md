Welcome to the Cogent wiki!

## What is Cogent?

Cogent is a restricted, polymorphic, higher-order and purely functional language with linear types and without the need for a trusted runtime or garbage collector.

In the context of Cogent, the adjectives above, mean the following:
* _restricted_: Cogent omits certain features that one might come to expect from a programming language. For instance, Cogent doesn’t support general recursion.
* _polymorphic_: This is similar to templates in C++ or generics in Rust.
* _higher-order_: Cogent uses software components like functions, modules or objects as values.
* _purely functional_: Cogent forbids changing state, mutable data. Evaluation is done similar to a mathematical function.
* _linear types_: ‘Objects'(Here object is used to very broadly define instances/variable of a particular type) can be used exactly once.
* _trusted runtime_: Cogent compiler generates C code, so the trusted component is limited to the C runtime system.
* _garbage collector_: Since Cogent compiler generates C code, we would manage memory manually, like we do in any C program.
