# Welcome to the kme-triangulation-problem wiki!

## The Problem
The problem we were given in our Kappa Mu Epsilon 10.10.2022 meeting was:
Given *n* numbers, if they are split in *k* ways, can we answer the questions below? The questions below were developed from the initial problem we were given:
is there a way to triangulate the graph of *n* vertices in *k* rows without overlap?

## The Questions to Answer
1. [What is the sequence of numbers for (*n*, *k*)?](https://github.com/LevyGra/kme-triangulation-problem/wiki/sequenceNumbers)
2. [Is there a different sequence that can be generated?](#)
3. [Can we develop a sequence of the lengths of sequences?](https://github.com/LevyGra/kme-triangulation-problem/wiki/sequenceOfSequenceLengths)
4. [Is the use of adjacency matrices better?](#)
5. [What is the formal "operation" of "pathing"?](#)
6. [Is pathing associative?](#)
7. [How much of a role does symmetry play?](#)
8. [Do symmetric graphs have symmetric sequences?](#)
9. [How unique are the sequences up to isomorphic?](#)

## Background Information and Constraints
### Constraints
 - *n* must be a positive, whole integer.
 - *k* must be a positive, whole integer that is a divisor of *n*. 
    - *k* also can't be equal to 1 or to *n* since that would develop a graph that is a single row or column and cannot, therefore, be triangulated.
    - We should only need to look at *k* values that are &#8804; &#8730;*n* when talking about valid *k* values to generate a sequence of the lengths of the triangulation sequences.
 - When referring to a graph, we are talking about a finite rectilinear lattice with *n* vertices and *k* rows with n/k vertices in each row.
    - Each square in the lattice is bisected by a line from the bottom-right corner to the top-left corner. This is how triangulation comes into play.
    - The way we number our graphs is by starting with 1 in the top-left corner and continuing horizontally across the graph and looping into the next row starting with (the start of the previous row + *k*).

### Background
- When originally learning about the problem, one of our first reference points to starting this graph traversal was [the traveling salesman problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem) that is talked about in computer science courses as a way of finding a solution to a [np-hard problem](https://en.wikipedia.org/wiki/NP-hardness) in different approaches to developing an algorithm to solve the problem. 
- After some discussion with other Drury professors, Dr. Barker mentioned that an [Eulerian path](https://en.wikipedia.org/wiki/Eulerian_path) is the thing we are trying to come up with in traversing the graphs.