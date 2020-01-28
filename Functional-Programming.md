# Functional Programming                                              https://en.wikipedia.org/wiki/Functional_programming
In computer science, functional programming is a programming paradigm—a style of building the structure and elements of computer programs—that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data.

**What functional programming isn't**
Before we talk about what functional programming is, let's talk about what it is not. In fact, let's talk about all the language constructs you should throw out (goodbye, old friends):

Loops
while
do...while
for
for...of
for...in
Variable declarations with var or let
Void functions
Object mutation (for example: o.x = 5;)
Array mutator methods
copyWithin
fill
pop
push
reverse
shift
sort
splice
unshift
Map mutator methods
clear
delete
set
Set mutator methods
add
clear
delete
Pure functions
Just because your program contains functions does not necessarily mean that you are doing functional programming. Functional programming distinguishes between pure and impure functions. It encourages you to write pure functions. A pure function must satisfy both of the following properties:

Referential transparency: The function always gives the same return value for the same arguments. This means that the function cannot depend on any mutable state.
Side-effect free: The function cannot cause any side effects. Side effects may include I/O (e.g., writing to the console or a log file), modifying a mutable object, reassigning a variable, etc.