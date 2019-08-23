* What is a Stack?
    A stack is a data structure that consists of Nodes. Each Node 
  references the next node in the stack, but does not reference it’s 
  previous. (so it's like a singly linked list)

* Some common terminology for a stack is :
  * Push - Nodes or items that are put into the stack are pushed O(1)
  * Pop - Nodes or items that are removed from the stack are popped 
    O(1)
  * Top - This is the top of the stack. O(1)
  * Peek - When you Peek you will view the Top node in the stack. 
   If the stack is empty, and you don’t Peek, you will receive a 
   NullReferenceException if you attempt to Pop. O(1)

* Stacks follow these concepts:

    * FILO concept: First In Last Out. This means that the first item 
    in the stack, will be the last item out.

    * LIFO concept: Last In First Out This means that the last item in 
    the stack, will be the first item out.

* Push is an **O(1)** operation because it takes the same amount of time, 
  no matter how many nodes you have in the stack.
  
* When you add a node, you wanna use push and re-assign the **Top** to 
  newly added node.
  Then you wanna set the next of the newly added node to the previous 
  node on the Top.

*When you remove a node from the Top, you need to create a reference 
 named Temp that points to the same node that Top points to.
 Then re-assign Top to the next node from current Top.
 Then remove the next reference from Temp and remove the previous Top.

* When conducting a Peek, you will only be viewing the Top node of the 
  stack. Traditionally, you always want to Peek before conducting a 
  Pop. This will ensure that you do not receive a NullExceptionError 
  on your Pop action. 



