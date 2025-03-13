# Array Problems (Striver's SDE Sheet)

## Problem - [73. Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/)

### Approach: Using First Row and First Column as Markers

This solution optimizes space complexity by using the first row and first column of the matrix itself to store information about which rows and columns need to be set to zero. Here's how it works:

1. **Initialize a Column Flag**:
   - `isCol` is used to check if the first column should be set to zero later.

2. **Mark Rows and Columns**:
   - Traverse the matrix (excluding the first column for now).
   - If an element `matrix[i][j]` is `0`, mark `matrix[i][0]` and `matrix[0][j]` as `0` to indicate that row `i` and column `j` need to be zeroed.

3. **Set Inner Matrix Elements to Zero**:
   - Traverse the matrix again, starting from index `(1,1)`, and set `matrix[i][j]` to `0` if either `matrix[i][0]` or `matrix[0][j]` is `0`.

4. **Handle First Row and First Column Separately**:
   - If `matrix[0][0]` is `0`, set the entire first row to `0`.
   - If `isCol` is `true`, set the entire first column to `0`.

### Time and Space Complexity:
- **Time Complexity**: \(O(M \times N)\), as we traverse the matrix twice.
- **Space Complexity**: \(O(1)\), as no extra space is used beyond a single boolean variable.

This approach avoids using extra memory while efficiently modifying the matrix in place.


### Code : 

```cpp
class Solution {
public:
    void setZeroes(vector<vector<int>>& matrix) {
        bool isCol = false;

        int R = matrix.size();
        int C = matrix[0].size();

        for(int i = 0; i < R; i++){
            if(matrix[i][0] == 0) isCol = true;

            for(int j = 1; j < C; j++){
                if(matrix[i][j] == 0){
                    matrix[i][0] = 0;
                    matrix[0][j] = 0;
                }
            }
        }

        for(int i = 1; i < R; i++){
            for(int j = 1; j < C; j++){
                if(matrix[i][0] == 0 || matrix[0][j] == 0){
                    matrix[i][j] = 0;
                }
            }
        }

        if(matrix[0][0] == 0){
            for(int j = 0; j < C; j++){
                matrix[0][j] = 0;
            }
        }

        if(isCol){
            for(int i = 0; i < R; i++){
                matrix[i][0] = 0;
            }
        }


    }
};
```