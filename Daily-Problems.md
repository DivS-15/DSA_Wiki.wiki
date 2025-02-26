## Daily LeetCode Challenges

### Problem - [1028. Recover a Tree From Preorder Traversal](https://leetcode.com/problems/recover-a-tree-from-preorder-traversal/)

### Algorithm

1. **Initialize** a stack to keep track of nodes at different depths.
2. **Initialize** `index` to `0` for traversing the traversal string.
3. **Iterate** while `index` is within the bounds of the traversal:
   - **Count** the number of dashes (`-`) to determine the **depth** of the current node.
   - **Extract** the numerical value of the node by iterating through the digits.
   - **Create** a new `TreeNode` with the extracted value.
   - **Adjust** the stack to ensure it aligns with the correct depth by **popping** elements if necessary.
   - **Attach** the newly created node to its parent:
     - If the top node of the stack has no left child, **assign** the new node as the **left child**.
     - Otherwise, **assign** it as the **right child**.
   - **Push** the new node onto the stack.
4. **Ensure** the root node is correctly identified by **popping** extra elements from the stack until only one remains.
5. **Return** the remaining node in the stack as the root of the reconstructed tree.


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

### Problem - [1524. Number of Sub-arrays With Odd Sum](https://leetcode.com/problems/number-of-sub-arrays-with-odd-sum/)

#### Code:
```cpp
class Solution {
public:
    int numOfSubarrays(vector<int>& arr) {
        const int mod = 1e9+7;
        int evenCount = 1;
        int oddCount = 0;

        long long total = 0;
        int prefix = 0;

        for(int num: arr){
            prefix += num;
            //odd prefix
            if(prefix & 1){
                total += evenCount;
                oddCount++; 
            }

            else{
                total += oddCount;
                evenCount++;
            }
        }

        return total % mod;
    }
};
```

### Problem - [1749. Maximum Absolute Sum of Any Subarray](https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray/)

#### Code:

```cpp
class Solution {
public:
    int maxAbsoluteSum(vector<int>& nums) {
        int minPrefix = 0, maxPrefix = 0;

        int prefixSum = 0;

        for(int num: nums){
            prefixSum += num;
            minPrefix = min(minPrefix, prefixSum);
            maxPrefix = max(maxPrefix, prefixSum);
        }

        return maxPrefix - minPrefix;
    }
};
```