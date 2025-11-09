# 🧠 Vectors and STL in C++

## 🎯 What is STL?
The **Standard Template Library (STL)** in C++ is a powerful library that provides **ready-to-use classes and functions** for handling data structures and algorithms.

STL is divided into **4 main components**:
| Component | Description | Example |
|------------|--------------|----------|
| **Containers** | Data structures to store objects | `vector`, `list`, `map` |
| **Algorithms** | Predefined functions for operations | `sort()`, `find()`, `reverse()` |
| **Iterators** | Pointers-like objects to access elements | `begin()`, `end()` |
| **Functors** | Function objects used with algorithms | `greater<int>()` |

---

## 💾 Vector in C++

### 🧩 What is a Vector?
A **vector** is a **dynamic array** that can **grow or shrink** at runtime.  
Unlike normal arrays, you don’t need to specify the size beforehand.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> nums = {1, 2, 3, 4, 5};
    nums.push_back(6);
    cout << nums[5]; // Output: 6
}
```

---

### ⚙️ Common Vector Operations

| Function | Description | Example |
|-----------|--------------|----------|
| `push_back(x)` | Add element at the end | `v.push_back(10);` |
| `pop_back()` | Remove last element | `v.pop_back();` |
| `size()` | Returns number of elements | `v.size();` |
| `empty()` | Checks if vector is empty | `v.empty();` |
| `front()` | Access first element | `v.front();` |
| `back()` | Access last element | `v.back();` |
| `clear()` | Removes all elements | `v.clear();` |
| `insert()` | Insert element at position | `v.insert(v.begin()+2, 99);` |
| `erase()` | Erase element at position | `v.erase(v.begin()+1);` |

---

### 🧠 Accessing Elements
```cpp
vector<int> v = {10, 20, 30, 40};

cout << v[0];        // 10
cout << v.at(2);     // 30
cout << v.front();   // 10
cout << v.back();    // 40
```

---

### 🔁 Iterating Through a Vector

#### 1. Using For Loop:
```cpp
for (int i = 0; i < v.size(); i++)
    cout << v[i] << " ";
```

#### 2. Using Range-based For Loop:
```cpp
for (int x : v)
    cout << x << " ";
```

#### 3. Using Iterators:
```cpp
for (auto it = v.begin(); it != v.end(); ++it)
    cout << *it << " ";
```

---

### 🚀 Vector with Functions
You can pass vectors **by reference** to functions to avoid copying:

```cpp
void printVector(const vector<int> &v) {
    for (int x : v)
        cout << x << " ";
}

int main() {
    vector<int> v = {1, 2, 3};
    printVector(v);
}
```

---

### ⚡ Sorting a Vector (Using STL Algorithm)
```cpp
#include <algorithm>

sort(v.begin(), v.end());             // ascending
sort(v.rbegin(), v.rend());           // descending
```

---

### 🧮 Useful STL Algorithms with Vectors

| Function | Description |
|-----------|--------------|
| `sort(v.begin(), v.end())` | Sorts elements |
| `reverse(v.begin(), v.end())` | Reverses order |
| `max_element(v.begin(), v.end())` | Returns iterator to max element |
| `min_element(v.begin(), v.end())` | Returns iterator to min element |
| `find(v.begin(), v.end(), x)` | Finds element `x` |
| `count(v.begin(), v.end(), x)` | Counts occurrences of `x` |

---

### 🧱 2D Vectors
Vectors can also store other vectors (like matrices).

```cpp
vector<vector<int>> matrix = {
    {1, 2, 3},
    {4, 5, 6}
};

cout << matrix[0][1]; // Output: 2
```

You can dynamically resize them too:
```cpp
vector<vector<int>> mat(3, vector<int>(3, 0)); // 3x3 matrix filled with 0
```

---

### ⚙️ Complex Example
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> nums = {5, 2, 8, 1, 3};

    sort(nums.begin(), nums.end());
    nums.erase(nums.begin());     // remove first
    nums.push_back(10);

    for (int n : nums)
        cout << n << " ";         // Output: 2 3 5 8 10
}
```

---

### 💡 Quick Tips
- Vectors handle their own memory, so no need for manual allocation.
- `v.capacity()` shows how much memory is allocated (can be more than size).
- Use `reserve()` to allocate in advance for performance.
- Prefer vectors over arrays for dynamic data.

---

### 🧾 Summary Table

| Feature | Array | Vector |
|----------|--------|---------|
| Size | Fixed | Dynamic |
| Memory | Static | Heap-managed |
| Safety | Low | High (bounds checked with `.at()`) |
| Performance | Faster (bare metal) | Slight overhead |
| STL Support | No | Yes |

---
Next try Some question in leet code
1. SIngle no. Q-136 (hint : use bitwise XOR)
2. Subarray Sum Q-53 (hint [[Subarray]])