* There are 2 types of trees that we are reading from the article:
  * Binary Trees
  * Binary Search Trees

* Common Terminology
1. Node - a node is the individual item/data that make up the data structure.
2. Root - The root is the first/top Node in a tree
Left Child - The node that is positioned to the left of the root
3. Right Child - The node that is positioned to the right of the root
4. Edge - The edge in a tree is the link between two nodes
5. Leaf - A leaf is the node that does not contain either a left child or a right child node.
6. Height - The height of a tree is determined by the number of edges from the root to the bottommost node. 

* Two categories of traversals in trees:
  1. Depth First
  2. Breadth first

* Depth first is a traversal that traverses the depth (height) of the tree.

* The different traversals determine at which point the Root is looked 
  at. Here are the three different depth first traversals broken down:

  1. Preorder
     Root, Left, Right
  2. Inorder
     Left, Root, Right
  3. Postorder
     Left, Right, Root
![](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/depthTraversal.PNG)

Preorder: A, B, D, E, C, F
Inorder: D, B, E, A, F, C
Postorder: D, E, B, F, C, A


* Resource : https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html