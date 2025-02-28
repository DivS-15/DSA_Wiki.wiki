# Meesho

## Problem - [1268. Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/)

### Approach 1 - Binary search prefix in the products array and insert next 3 strings into answer array

```cpp
class Solution {
public:
    vector<vector<string>> suggestedProducts(vector<string>& products, string searchWord) {
        //naive binary search on the prefix

        sort(products.begin(), products.end());

        vector<vector<string>> result;
        string prefix = "";
        for(char c: searchWord){
            prefix += c;

            int index = lower_bound(products.begin(), products.end(), prefix) - products.begin();
            vector<string> ans;
            for(int i = 0; i < 3 && (index + i) < products.size(); i++){
                //make sure the string we're inserting matches the current prefix
                if(products[index + i].substr(0, prefix.size()) == prefix)
                ans.push_back(products[index + i]);
            }
            result.push_back(ans);
        }

        return result;
    }
};
```

### Approach 2: Trie-Based Search for Suggested Products

### **1. Trie Data Structure**
- We use a **Trie** (prefix tree) to efficiently store and search for words with a given prefix.
- Each node in the Trie contains:
  - A flag `isWord` to mark the end of a valid word.
  - An array `children` (size 26 for lowercase English letters) to store pointers to child nodes.

### **2. Trie Construction**
- Insert each word from `products` into the Trie.
- While inserting, traverse character by character, creating child nodes as needed.
- Mark the last character of each word as `isWord = true`.

### **3. Finding Words with a Given Prefix**
- For each prefix of `searchWord`, traverse the Trie to find its corresponding node.
- Perform a **Depth-First Search (DFS)** from this node to find up to 3 lexicographically smallest words.

### **4. DFS Traversal for Lexicographical Order**
- Starting from the Trie node representing the prefix:
  - If the current node marks the end of a word (`isWord = true`), add it to the result.
  - Recursively explore child nodes from `'a'` to `'z'` to maintain lexicographical order.
  - Stop once we collect 3 words.

### **5. Main Algorithm (Suggested Products)**
- Insert all `products` into the Trie.
- Iterate through each character of `searchWord`, forming prefixes.
- Use `getWordsStartingWith(prefix)` to fetch up to 3 lexicographically sorted words.
- Store the results in a `vector<vector<string>>`.

### **Time Complexity Analysis**
- **Trie Construction**: \(O(N*M)\), where \(N\) is the number of words and \(M\) is the max word length.
- **Prefix Search**: \(O(M + 3)\) per query (traversal + collecting up to 3 words).
- **Overall Complexity**: \(O(NM + QM)\) (where \(Q\) is the length of `searchWord`).

```cpp
// Custom class Trie with function to get 3 words starting with given prefix
class Trie
{
    // Node definition of a trie
    struct Node {
        bool isWord = false;
        vector<Node *> children{vector<Node *>(26, NULL)};
    } * Root, *curr;

    // Runs a DFS on trie starting with given prefix and adds all the words in the result, limiting result size to 3
    void dfsWithPrefix(Node * curr, string & word, vector<string> & result) {
        if (result.size() == 3)
            return;
        if (curr->isWord)
            result.push_back(word);

        // Run DFS on all possible paths.
        for (char c = 'a'; c <= 'z'; c++)
            if (curr->children[c - 'a']) {
                word += c;
                dfsWithPrefix(curr->children[c - 'a'], word, result);
                word.pop_back();
            }
    }

public:
    Trie() {
        Root = new Node();
    }
    // Inserts the string in trie.
    void insert(string & s) {
        // Points curr to the root of trie.
        curr = Root;
        for (char &c : s) {
            if (!curr->children[c - 'a'])
                curr->children[c - 'a'] = new Node();
            curr = curr->children[c - 'a'];
        }
        // Mark this node as a completed word.
        curr->isWord = true;
    }
    vector<string> getWordsStartingWith(string & prefix) {
        curr = Root;
        vector<string> result;

        // Move curr to the end of prefix in its trie representation.
        for (char &c : prefix) {
            if (!curr->children[c - 'a'])
                return result;
            curr = curr->children[c - 'a'];
        }
        dfsWithPrefix(curr, prefix, result);
        return result;
    }
};
class Solution {
public:
    vector<vector<string>> suggestedProducts(vector<string> &products,
                                             string searchWord) {
        Trie trie=Trie();
        vector<vector<string>> result;

        // Add all words to trie.
        for(string &w:products)
            trie.insert(w);
        string prefix;
        for (char &c : searchWord) {
            prefix += c;
            result.push_back(trie.getWordsStartingWith(prefix));
        }
        return result;
    }
};
```
