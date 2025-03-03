# Union Find
## Template 

```cpp
// Union-Find (Disjoint Set) Template
class UnionFind {
private:
    vector<int> parent;  // Stores the parent/representative of each element
    vector<int> rank;    // Stores the rank (approximate depth) of each tree
    vector<int> size;    // Stores the size of each component
    int components;      // Tracks number of distinct components

public:
    // Initialize with n elements (0 to n-1)
    UnionFind(int n) {
        parent.resize(n);
        rank.resize(n, 0);
        size.resize(n, 1);
        components = n;
        
        // Initially, each element is its own parent
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }
    
    // Find the representative (root) of the set containing element x
    // Uses path compression for efficiency
    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);  // Path compression
        }
        return parent[x];
    }
    
    // Union (merge) the sets containing elements x and y
    // Returns true if x and y were in different sets before merging
    bool unite(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);
        
        // Already in the same set
        if (rootX == rootY) {
            return false;
        }
        
        // Union by rank: attach smaller rank tree under root of higher rank tree
        if (rank[rootX] < rank[rootY]) {
            parent[rootX] = rootY;
            size[rootY] += size[rootX];
        } else if (rank[rootX] > rank[rootY]) {
            parent[rootY] = rootX;
            size[rootX] += size[rootY];
        } else {
            // If ranks are the same, make one the root and increment its rank
            parent[rootY] = rootX;
            rank[rootX]++;
            size[rootX] += size[rootY];
        }
        
        components--;  // Decrease the count of components
        return true;
    }
    
    // Check if elements x and y are in the same set
    bool connected(int x, int y) {
        return find(x) == find(y);
    }
    
    // Get the size of the component containing element x
    int getSize(int x) {
        return size[find(x)];
    }
    
    // Get the number of components
    int getComponentCount() {
        return components;
    }
};
```

### Problem - [323. Number of Connected Components in an Undirected Graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)

The problem asks us to count the number of connected components in an undirected graph with `n` nodes and a list of `edges`.

### Approach: Count Connected Components using Union-Find


## Solution
We use the Union-Find (Disjoint Set) data structure to efficiently track connected components.

### Algorithm
1. **Initialize**: Create a Union-Find data structure with `n` nodes, where each node starts as its own separate component.
   - Set the initial component count to `n`.

2. **Process Edges**: For each edge (u, v) in the input:
   - Use the Union-Find structure to merge the components containing nodes u and v.
   - If the union operation actually connects two previously separate components, decrement the component count.

3. **Return**: The final component count represents the number of connected components in the graph.

### Union-Find Implementation Details
The Union-Find structure includes:
- **Parent Array**: Tracks the parent/representative of each node.
- **Size Array**: Tracks the size of each component for union by size optimization.
- **Find Operation**: Finds the representative of a node's component with path compression.
- **Union Operation**: Merges two components, keeping the tree balanced by attaching the smaller tree to the larger one.

### Time Complexity
- Initialization: O(n)
- Processing edges: O(m × α(n)), where m is the number of edges and α(n) is the inverse Ackermann function (nearly constant).
- Overall: O(n + m × α(n)), which is nearly linear.

### Space Complexity
- O(n) for the Union-Find data structure.

```cpp
class UnionFind {
    vector<int> size;
    vector<int> parent;

public:
     UnionFind(int sz) {
        // size is 1
        size.assign(sz, 1);
        parent.resize(sz);
        for (int i = 0; i < sz; i++) {
            parent[i] = i;
        }
    }
    bool unionNodes(int x, int y) {
        int set_x = findParent(x, parent);
        int set_y = findParent(y, parent);
        if (set_x == set_y) // already in the same component
            return false;

        if (size[set_x] > size[set_y])
            swap(set_x, set_y);

        parent[set_x] = set_y;
        size[set_y] += size[set_x];

        return true;
    }

    int findParent(int x, vector<int>& parent) {
        if (parent[x] != x)
            return parent[x] = findParent(parent[x], parent);

        return parent[x];
    }
};
class Solution {
public:
    int countComponents(int n, vector<vector<int>>& edges) {
        UnionFind uf(n);
        int componentCount = n;
        for (auto& edge : edges) {
            if(uf.unionNodes(edge[0], edge[1])){
                componentCount--;
            }
        }

        return componentCount;
    }
};
```

# Shortest Path Algorithms

### Problem - [505. The Maze II](https://leetcode.com/problems/the-maze-ii/)

This problem involves finding the shortest path in a maze where:
- A ball can roll in four directions (up, down, left, right)
- The ball keeps rolling until hitting a wall
- We need to find the shortest path (in terms of distance) from a start position to a destination

### Algorithm Selection
Since we need to find the shortest path where weights (distances) vary, Dijkstra's algorithm is the appropriate choice.

## Key Components

### 1. Distance Matrix
- Initialize a distance matrix with INT_MAX for all cells
- Set distance[start] = 0

### 2. Priority Queue
- Use a min priority queue to always process the cell with the smallest distance first
- Format: {distance, {x, y}}

### 3. Ball Rolling Mechanics
- For each direction, roll the ball until hitting a wall
- Count steps taken during rolling
- Update distances if we find a shorter path

### 4. Termination Conditions
- Return distance[destination] if reachable
- Return -1 if the destination is unreachable

## Time and Space Complexity
- Time Complexity: O(m*n*log(m*n)) where m and n are maze dimensions
- Space Complexity: O(m*n) for the distance matrix and priority queue

## Edge Cases
- Check for boundary conditions before accessing the maze
- Handle the case where the destination is unreachable
- Skip redundant explorations if we've found a better path already

```cpp
typedef pair<int, pair<int, int>> pii;

class Solution {
public:
    int shortestDistance(vector<vector<int>>& maze, vector<int>& start,
                         vector<int>& dest) {
        int m = maze.size();
        int n = maze[0].size();
        vector<vector<int>> directions = {{-1, 0}, {1, 0}, {0, 1}, {0, -1}};

        priority_queue<pii, vector<pii>, greater<pii>> pq;
        // {distance, {x, y}}
        pq.push({0, {start[0], start[1]}});

        vector<vector<int>> distance(m, vector<int>(n, INT_MAX));
        distance[start[0]][start[1]] = 0;

        while (!pq.empty()) {
            auto [dist, pos] = pq.top();
            auto [x, y] = pos;
            pq.pop();

            // Skip if we've found a better path already
            if (dist > distance[x][y])
                continue;

            for (auto& dir : directions) {
                int nx = x;
                int ny = y;
                int steps = 0;
                //keep rolling the ball until you hit a wall
                while(isValidCell(nx + dir[0], ny + dir[1], maze) && maze[nx + dir[0]][ny + dir[1]] == 0){
                    nx += dir[0];
                    ny += dir[1];
                    steps++;
                }

                if(distance[nx][ny] > distance[x][y] + steps){
                    distance[nx][ny] = distance[x][y] + steps;
                    pq.push({distance[nx][ny], {nx, ny}});
                }
            }
        }

        return distance[dest[0]][dest[1]] == INT_MAX ? -1 : distance[dest[0]][dest[1]];
    }

private:
    bool isValidCell(int row, int col, vector<vector<int>>& maze) {
        int m = maze.size();
        int n = maze[0].size();

        return (row < m && col < n && row >= 0 && col >= 0);
    }
};
```