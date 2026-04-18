# 🌳 Binary Tree Paths (LeetCode 257)

## 🧩 Problem Statement

Given the `root` of a binary tree, return all **root-to-leaf paths** in any order.

A **leaf** is a node with no children.

---

## 📌 Example

**Input:**

```
    1
   / \
  2   3
   \
    5
```

**Output:**

```
["1->2->5", "1->3"]
```

---

## 🚀 Approach (DFS - Recursion)

* Traverse the tree using **Depth First Search (DFS)**
* Maintain a `path` string while traversing
* When a **leaf node** is reached:

  * Add the path to the result
* Use `"->"` to connect node values

---

## 💻 C++ Solution

```cpp
class Solution {
public:
    void dfs(TreeNode* root, string path, vector<string>& result) {
        if (!root) return;

        if (!path.empty()) path += "->";
        path += to_string(root->val);

        if (!root->left && !root->right) {
            result.push_back(path);
            return;
        }

        dfs(root->left, path, result);
        dfs(root->right, path, result);
    }

    vector<string> binaryTreePaths(TreeNode* root) {
        vector<string> result;
        dfs(root, "", result);
        return result;
    }
};
```

---

## ⏱ Time & Space Complexity

* **Time Complexity:** `O(N)`
* **Space Complexity:** `O(N)`

---
