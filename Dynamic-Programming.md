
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