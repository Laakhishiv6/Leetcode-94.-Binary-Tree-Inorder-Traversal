# Leetcode-94.-Binary-Tree-Inorder-Traversal
# Description
Given the root of a binary tree, return the inorder traversal of its nodes' values.
# Solution
In the given problem we have been given a binary tree and we have to return its inorder traversal

Inorder traversal:
It is a Type of tree traversal technique which searches for the root's left , followed by the root value and then root's right value.

<img width="695" height="354" alt="image" src="https://github.com/user-attachments/assets/d00021e3-c5db-4988-9cee-da5f8b6a0770" />

# Algorithm
1. Create an empty array named res
2. define a helper function named inorder inside the main function , for recursive calls.
3. Let's check the base condition which is whether the root is Null or not.
4. Else recursively call the inorder function for root's left value .
5. Then append the root value.
6. After this again recursively call the inorder function which loops through the root's right value.
7. Return the result.
# Code
class Solution:

    def inorderTraversal(self, root: Optional[TreeNode]) -> List[int]:
        res = []

        def inorder(node):
            if root is None:
                return None
            inorder(root.left)
            res.append(root.val)
            inorder(root.right)

        inorder(root)
        return res

# Complexity
Time Complexity

Each node is visited exactly once.

No repeated work is done.

So total time = O(n), where n is the number of nodes in the tree.

Space Complexity:
Auxiliary Stack Space (due to recursion):

Output List Space (res):

Stores all n node values → O(n)
