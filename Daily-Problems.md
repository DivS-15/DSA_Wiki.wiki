## Daily LeetCode Challenges

### Problem - [1028. Recover a Tree From Preorder Traversal](https://leetcode.com/problems/recover-a-tree-from-preorder-traversal/)

#### Code:

```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left),
 * right(right) {}
 * };
 */
class Solution {
public:
    TreeNode* recoverFromPreorder(string traversal) {
        stack<TreeNode*> st;
        
        int ind = 0;

        int n = traversal.length();
        
        while (ind < n) {
            int depth = 0;

            while (ind < n && traversal[ind] == '-') {
                ind++;
                depth++;
            }
            int val = 0;
            while (ind < n && traversal[ind] <= '9' && traversal[ind] >= '0') {
                val = 10 * val + (traversal[ind] - '0');
                ind++;
            }

            TreeNode* node = new TreeNode(val);

            while (st.size() > depth) {
                st.pop();
            }
            if (!st.empty()) {
                if (st.top()->left == nullptr) {
                    st.top()->left = node;
                } else {
                    st.top()->right = node;
                }
            }

            st.push(node);
        }

        while (st.size() > 1) {
            st.pop();
        }

        return st.top();
    }
};
```