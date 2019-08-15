* Data structure:
    There are 2 main kinds of data structures: Linear or non-linear data 
  structures.
    For linear structure, there is an order to how they are contructed 
  and traversed and a sequence. (arrays)
    For non-linear structure, items don’t have to be arranged in order, 
  which means that we could traverse the data structure non- 
  sequentially.(tress and graphs)

* The biggest differentiator between arrays and linked lists is the way that they use memory in our machines. 
    For arrays, if there are 7 elements in the array, you have to 
  clear 7 bytes of memory, one next to another in the computer to 
  store them. (static data structures) 
    If more elements needed to be added to a static data structure and 
  it didn’t have enough memory, you’d need to copy the data of that 
  array, for example, and recreate it with more memory, so that you 
  could add elements to it.
    For linked list, it doesn't need 7 bytes of memory all in one 
  place.Linked lists don’t need to take up a single block of memory; 
  instead, the memory that they use can be scattered throughout. 
  (dynamic data structures)
    a dynamic data structure can shrink and grow in memory. It doesn’t 
  need a set amount of memory to be allocated in order to exist, and 
  its size and shape can change, and the amount of memory it needs can 
  change as well.

* Parts of a linked list
  * A linked list is made up of a series of nodes, which are the 
  elements of the list.
  * Head:The starting point of the list is a reference to the first 
  node, which is referred to as the head.
  * The end of the list isn’t a node, but rather a node that points to 
  null, or an empty value.
  * A single node is also pretty simple. It has just two parts: data, 
  or the information that the node contains, and a reference to the 
  next node.
    A single node doesn’t know how long the linked list is, and it may 
  not necessarily even know where it starts, or where it ends. All a 
  node is concerned with is the data it contains, and which node its 
  pointer references to — the next node in the list.

  * Lists for all shapes and sizes
    * Singly linked lists are the simplest type of linked list, based 
  solely on the fact that they only go in one direction. There is a 
  single track that we can traverse the list in; we start at the head 
  node, and traverse from the root until the last node, which will end 
  at an empty null value.
    * A doubly linked list, because there are two references contained 
  within each node: a reference to the next node, as well as the 
  previous node.
  
