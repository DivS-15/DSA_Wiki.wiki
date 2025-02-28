
## DP Notes

### Problem: [Round Trip](https://practice.geeksforgeeks.org/contest/gfg-weekly-178-rated-contest/problems)

#### C++ Code:
```cpp
class Solution {
  public:
    void dfs(int node, int parent, 
    vector<vector<pair<int, int>>>& adj, vector<long long>& dp,
    vector<int>& a) {
        
        dp[node] = a[node]; // Reach at node for the 1st time adds the excitement
        for(auto& neighbour: adj[node]) {
            int next = neighbour.first;
            int len = neighbour.second;
            
            if(next == parent) continue;
            dfs(next, node, adj, dp, a);
            
            dp[node] += max(0LL, dp[next] - 2LL * len);
        }
    }
    
    long long roundTrip(int n, vector<int> &a, vector<vector<int>> &g) {
        vector<vector<pair<int, int>>> adj(n);
        
        for(int i = 0; i < n-1; i++) {
            int u = g[i][0], v = g[i][1], len = g[i][2];
            --u; --v;
            adj[u].push_back({v, len});
            adj[v].push_back({u, len});
        }
        
        vector<long long> dp(n);
        dfs(0, -1, adj, dp, a);
        
        long long ans = 0;
        for(int i = 0; i < n; i++){
            ans = max(ans, dp[i]);
        }
        
        return ans;
    }
};
```

### Problem: [Maximum no. of moves in a grid](https://leetcode.com/problems/maximum-number-of-moves-in-a-grid/description/)


#### BFS

To correctly find the maximum number of moves, you should:

1.  Use BFS Level by Level:

-   Each BFS level corresponds to one move.

-   Increment ans for each level you traverse.

3.  Avoid Counting Moves Individually:

-   Instead of counting valid moves from each cell, simply track how many levels you've gone through in BFS.

5.  Ensure Cells Are Not Revisited Unnecessarily:

-   To optimize, you can use a visited matrix to keep track of cells you've already processed at a certain level. However, given the constraints, this might not be strictly necessary.

#### Code

```cpp

class Solution {
public:
    int maxMoves(vector<vector<int>>& grid) {
        vector<pair<int, int>> directions = {{-1, 1}, {0, 1}, {1, 1}};
        queue<pair<int, int>> q;
        vector<vector<bool>> visited(grid.size(), vector<bool>(grid[0].size(), false));
        int ans = 0;

        for (int i = 0; i < grid.size(); i++) {
            q.push({i, 0});
            visited[i][0] = true;
        }
        while (!q.empty()) {
            int n = q.size();
            bool moved = false;
            for (int i = 0; i < n; i++) {
                auto node = q.front();
                q.pop();

                int row = node.first;
                int col = node.second;

                // iterate to next required cell;

                for (auto& dir : directions) {
                    int newR = row + dir.first;
                    int newC = col + dir.second;

                    if (isValidCell(newR, newC, grid, visited)) {
                        if (grid[newR][newC] > grid[row][col]) {
                            visited[newR][newC] = true;
                            q.push({newR, newC});

                            moved = true;

                        }

                        else
                            continue;
                    }
                }
            }
            if (moved)
                ans++;
        }
        return ans;
    }

    bool isValidCell(int x, int y, vector<vector<int>>& grid, vector<vector<bool>>& visited) {
        return (x < grid.size() && y < grid[0].size() && x >= 0 && y >= 0 && !visited[x][y]);
    }
};

```

#### Top Down DP

```cpp
class Solution {
public:
    const int dirs[3] = {-1, 0, 1};

    int dfs(int row, int col, vector<vector<int>>& grid,
            vector<vector<int>>& dp) {

        int M = grid.size(), N = grid[0].size();
        
        if (dp[row][col] != -1) {
            return dp[row][col];
        }
        int maxMoves = 0;

        for (int dir : dirs) {
            int new_r = row + dir, new_c = col + 1;
            if (new_r < M && new_c < N && new_r >= 0 && new_c >= 0 &&
                grid[new_r][new_c] > grid[row][col])
                maxMoves = max(maxMoves, 1 + dfs(new_r, new_c, grid, dp));
        }
        return dp[row][col] = maxMoves;
    }
    int maxMoves(vector<vector<int>>& grid) {
        int maxM = 0;
        vector<vector<int>> dp(grid.size(), vector<int>(grid[0].size(), -1));
        for(int i = 0; i < grid.size(); i++){
            maxM = max(maxM, dfs(i, 0, grid, dp));
        }

        return maxM;
    }
};
```

### DP on strings [1092. Shortest Common Supersequence](https://leetcode.com/problems/shortest-common-supersequence/)

#### Algorithm Steps for Shortest Common Supersequence (SCS)

#### 1. **Initialize Variables**
   - Let `s1` and `s2` be the two input strings.
   - Define `n` as the length of `s1` and `m` as the length of `s2`.

#### 2. **Construct the DP Table**
   - Create a 2D vector `dp` of size `(n+1) x (m+1)` initialized with zeros.
   - Iterate over the indices `i` (from `1` to `n`) and `j` (from `1` to `m`):
     - If `s1[i-1] == s2[j-1]`, set `dp[i][j] = 1 + dp[i-1][j-1]` (match case).
     - Else, set `dp[i][j] = max(dp[i-1][j], dp[i][j-1])` (take max of left and top values).

#### 3. **Backtrack to Build the Supersequence**
   - Initialize two pointers `i = n` and `j = m`.
   - Create an empty string `ans` to store the result.
   - While `i > 0` and `j > 0`:
     - If `s1[i-1] == s2[j-1]`, append `s1[i-1]` to `ans` and decrement both `i` and `j`.
     - Else, if `dp[i-1][j] > dp[i][j-1]`, append `s1[i-1]` to `ans` and decrement `i`.
     - Otherwise, append `s2[j-1]` to `ans` and decrement `j`.

#### 4. **Append Remaining Characters**
   - If `i > 0`, append the remaining characters of `s1` to `ans`.
   - If `j > 0`, append the remaining characters of `s2` to `ans`.

#### 5. **Reverse and Return the Result**
   - Reverse the string `ans` (as characters were appended in reverse order).
   - Return `ans` as the shortest common supersequence.

```cpp
class Solution {
public:
    string shortestCommonSupersequence(string s1, string s2) {
        int m = s1.length(), n = s2.length();

        vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
        //first create the lcs table using bottom-up dp
        for(int i = 1; i <= m; i++){
            for(int j = 1; j <= n; j++){
                if(s1[i-1] == s2[j-1]){
                    dp[i][j] = 1 + dp[i-1][j-1];
                }
                else{
                    dp[i][j] = max(dp[i-1][j], dp[i][j-1]);
                }
            }
        }

        //then use it to add characters in the ans string, add common chars once and account for differing chars
        int i = m, j = n;
        string ans = "";

        while(i > 0 && j > 0){
            //if match then add once and update i & j
            if(s1[i-1] == s2[j-1]){
                ans += s1[i-1];
                i--;
                j--;
            }
            //see where the maximum came from in the dp table, go up or left and add char from either string (depending up or left, i-1 or j-1)
            else if(dp[i-1][j] > dp[i][j-1]){
                //going up
                ans += s1[i-1]; //add from s1 string
                i--; //trim s1

            }

            else { // else it came from left then do accordingly
                ans += s2[j-1];
                j--;
            }
        }

        // account for any remaining characters in either string

        while(i > 0){
            ans += s1[i-1];
            i--;
        }

        while(j > 0){
            ans += s2[j-1];
            j--;
        }

        reverse(ans.begin(), ans.end());
        return ans;
    }
};
```
