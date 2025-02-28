### Meesho

#### Problem - [1268. Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/)

#### Approach 1 - Binary search prefix in the products array and insert next 3 strings into answer array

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