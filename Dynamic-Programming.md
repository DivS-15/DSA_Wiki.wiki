# Dynamic Programming (DP) Notes

## GFG Contest 178 - DP on Graphs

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
