# Read 5
## Linked Lists
### Basics
Linked lists are one of the simple types of data structures. They are traditionally made up of a series of _nodes_ that contain a value and a reference to the next _node_ in the list. The most basic is a singly linked list where each _node_ is just aware of the next in the chain. Next is doubly linked list which can be used in a manner where the _node_ is aware of the previous and next _node_ or have two different _nodes_ to make a tree.
### Creating
When creating a linked list you first need a head that keeps track of the first value. All nodes after the first are made as a reference in the previous node. THe last node on the list should have a next value to reflect that I.E. `None`.
### Using
When you are using a link list first a pointer is needed. This keeps track of where you are in the list and as you traverse keeps track of your current value. Unlike with lists and arrays there is no easy way to find the length so rather then using a for loop, a while loop is more appropriate in most occasions.