# Trees

Trees are **non-linear hierarchical** data structures. They are useful for representing hierarchy and are often used for sorted data. Trees are usually implemented through **nodes** that contain **data** and **pointers to children nodes**.

<img src="images/trees.png" alt="drawing" width="500"/>

- **Height of a Node**: the number of edges from the node to the deepest leaf (ie. the longest path from the node to a leaf node).
- **Depth of a Node**: the number of edges from the node to the tree's root node.
- Degree of a Node: the total number of branches of that node.
- Forest: A collection of disjoint trees.
- **Height of a Tree**: the height of the root node or the depth of the deepest node.
- **Depth of a Tree**: depth of the root.
- **Width (or diameter) of a Tree**: number of nodes on the longest path between any two leaf nodes.

<img src="images/height_vs_depth.png" alt="drawing" width="200"/>

### Types of trees:

- [General Tree](https://github.com/JoanaMota/LearnCPP/wiki/Trees#a-general-tree)
- [Binary Tree](https://github.com/JoanaMota/LearnCPP/wiki/Trees#binary-tree)
- [Binary Search Tree (BST)](https://github.com/JoanaMota/LearnCPP/wiki/Trees#binary-search-tree-bst)
- [AVL Tree](https://github.com/JoanaMota/LearnCPP/wiki/Trees#avl-tree)
- [B Tree](https://github.com/JoanaMota/LearnCPP/wiki/Trees#b-tree)
- [B+ Tree](https://github.com/JoanaMota/LearnCPP/wiki/Trees#b-tree-1)
- [Red-Black Tree](https://github.com/JoanaMota/LearnCPP/wiki/Trees#red-black-tree)
- [Heap](https://github.com/JoanaMota/LearnCPP/wiki/Heaps)

## Ways to traverse a Tree:

Linear data structures like arrays, stacks, queues, and linked list have only one way to read the data. But a hierarchical data structure like a tree **can be traversed in different ways**.

```
#      A
#    /   \
#   B     C
#  / \   / \
# D   E F   G
```

**Breadth-first-search (BFS) or Level order traversal:**

- Goes level by level (A BC DEFG)
- Uses [Queues](https://github.com/JoanaMota/LearnCPP/wiki/Stacks-Queues#queue---fifo-first-in-first-out-stdqueue)
- Slower than DFS
- Time Complexity: O(Vertices + Edges)
```cpp
std::queue<TreeNode *> q;
q.push(root);
while (!q.empty())
{
    TreeNode *temp = q.front();
    std::cout << temp->val << " ";
    q.pop();
    if (temp->left != NULL)
        q.push(temp->left);
    if (temp->right != NULL)
        q.push(temp->right);
}
```

**Depth-first-search (DFS):**

- Uses [Stacks](https://github.com/JoanaMota/LearnCPP/wiki/Stacks-Queues#stack---lifo-last-in-first-out-stdstack) when not recursive
- Time Complexity: O(Vertices + Edges)
- Types:
  - pre-order : **value**->left->right (ABDECFG)
    ```cpp
    std::cout << root->val << " ";
    preorder(root->left)
    preorder(root->right)
    ```
  - in-order : left->**value**->right (DBEAFCG)
    ```cpp
    inorder(root->left)
    std::cout << root->val << " ";
    inorder(root->right)
    ```
  - post-order : left->right->**value** (DEBFGCA)
    ```cpp
    postorder(root->left)
    postorder(root->right)
    std::cout << root->val << " ";
    ```

<img src="images/tree_traversal.png" alt="drawing" width="300"/>

### Search:

Trees provide moderate access/search, quicker than Linked List and slower than arrays.

### Insertion:

Trees provide moderate insertion/deletion, quicker than Arrays and slower than Unordered Linked Lists.

## A General Tree

This is the basic representation of a tree. It has a node and one or more child nodes. The top-level node i.e. the root node is present at level 1 and all the other nodes may be present at various levels.

## Binary Tree

It's a tree whose elements have at most 2 children, which are normally called the left and the right child.

A Binary Tree node looks like this:

```cpp
struct TreeNode
{
    int data;
    TreeNode *left;
    TreeNode *right;
    TreeNode(int f_data)
    {
        this->data = f_data;
        left = NULL;
        right = NULL;
    }
};
```

### Types of Binary Trees

- **Full Binary Tree**: very parent/internal node has either **two or no children**.
- **Perfect Binary Tree**: every internal node has **exactly two child** nodes and all the **leaf** nodes are at the **same level**.
- **Complete Binary Tree**: All the leaf elements must lean towards the left. The last leaf element might not have a right sibling.
- **Degenerate or Pathological Tree**: nodes have a single child either left or right.
- **Skewed Binary Tree**: is a pathological/degenerate tree in which the tree is either dominated by the left nodes or the right nodes. left-skewed binary tree and right-skewed binary tree.
- **Balanced Binary Tree**: tree in which the height of the left and right subtree of any node differ by not more than 1.

|         Full Binary Tree         |         Perfect Binary Tree         |         Complete Binary Tree         |            Degenerate Tree             |         Balanced Binary Tree         |         Unbalanced Binary Tree         |
| :------------------------------: | :---------------------------------: | :----------------------------------: | :------------------------------------: | :----------------------------------: | :------------------------------------: |
| ![](images/full-binary-tree.png) | ![](images/perfect-binary-tree.png) | ![](images/complete-binary-tree.png) | ![](images/degenerate-binary-tree.png) | ![](images/balanced-binary-tree.png) | ![](images/unbalanced-binary-tree.png) |

### Search, Insertion and Deletion

**Time Complexity:** O(n)
We need to traverse through all elements.

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Trees/binary_tree.cpp)

## Binary Search Tree BST

Used to quickly check whether an element is present in a set or not, since it allows us to maintain a sorted list of numbers. It's **binary** because each tree node has a maximum of two children and it's **search** tree because it can be used to search for the presence of a number in **O(log(n))** time.

In a BST **all nodes of left subtree are less than the root node**.

<img src="images/bst.png" alt="drawing" width="400"/>

[Set](https://github.com/JoanaMota/LearnCPP/wiki/Sets-Maps#sets-stdset) is the implementation of Binary Search Trees in the STL.

### Search, Insertion and Deletion

**Time Complexity:** Average: O(height), Worst Case: O(n)

:warning: Doing an **In-order Traversal** in a **BST** outputs the values in ascending order.

When **Searching** if the value is below the root, we can say for sure that the value is not in the right subtree; we need to only search in the left subtree.

**Inserting** a value in the correct position is similar to searching because we try to maintain the rule that the left subtree is lesser than root and the right subtree is larger than root. We always insert a leaf node.

**Delete**

- Leaf node: we just simply delete the node from the tree;
- Parent node with only 1 child:
  1. replace the node with the child node;
  2. remove the child node from its original position.
- Parent node with 2 children:
  1. Get the inorder successor of that node(in this example is 4).
  2. Replace the node with the inorder successor.
  3. Remove the inorder successor from its original position.
     |              1               |              2               |              3               |
     | :--------------------------: | :--------------------------: | :--------------------------: |
     | ![](images/bst-delete-1.png) | ![](images/bst-delete-2.png) | ![](images/bst-delete-3.png) |

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Trees/binary_search_tree.cpp)

## [AVL Tree](https://www.programiz.com/dsa/avl-tree)

AVL tree is a self-balancing binary search tree in which each node maintains extra information called a balance factor whose value is either -1, 0 or +1.

<img src="images/avl_tree.png" alt="drawing" width="300"/>

## [B Tree](https://www.programiz.com/dsa/b-tree)

B-tree is a special type of self-balancing search tree in which each node can contain more than one key and can have more than two children.

<img src="images/b-tree.png" alt="drawing" width="300"/>

## [B+ Tree](https://www.programiz.com/dsa/b-plus-tree)

<img src="images/b+tree.png" alt="drawing" width="300"/>

## [Red-Black Tree](https://www.programiz.com/dsa/red-black-tree)

Red-Black tree is a self-balancing binary search tree in which each node contains an extra bit for denoting the color of the node, either red or black.

<img src="images/red-black-tree.png" alt="drawing" width="300"/>

[Map](https://github.com/JoanaMota/LearnCPP/wiki/Sets-Maps#maps-stdmap) is the implementation of self-balancing Red-Black Trees in the STL.
