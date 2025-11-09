# 🎯 Arrays in C++

## 🧠 What Is an Array?
An **array** is a collection of elements of the same data type, stored in **contiguous memory locations**.

It allows you to store multiple values in one variable instead of declaring separate variables.

Example:
```cpp
int numbers[5] = {10, 20, 30, 40, 50};
```

---

## 🧩 Key Features
- Fixed size (defined at compile time)
- Elements are indexed starting from **0**
- Stored in contiguous memory
- Fast random access using index

---

## ⚙️ Declaring and Initializing Arrays

### 1. Declaration
```cpp
int arr[5];           // declares an array of 5 integers
float prices[10];     // array of 10 floats
char letters[26];     // array of 26 characters
```

### 2. Initialization
```cpp
int arr[5] = {1, 2, 3, 4, 5};       // full initialization
int nums[] = {10, 20, 30};          // size inferred automatically
int mix[5] = {1, 2};                // remaining values are 0
char name[6] = {'H','e','l','l','o','\0'}; // string style
```

---

## 🔢 Accessing Array Elements
Each element is accessed using its index (starting from 0).

```cpp
cout << arr[0];  // first element
cout << arr[4];  // fifth element
arr[2] = 100;    // modify third element
```

---

## 🧮 Array Traversal
```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    for (int i = 0; i < 5; i++) {
        cout << arr[i] << " ";
    }
    return 0;
}
```

Output:
```
10 20 30 40 50
```

---

## 🧠 Memory Layout
All elements of an array are stored **sequentially** in memory.

If `arr` starts at address `1000` and each `int` is 4 bytes:
```
arr[0] → 1000
arr[1] → 1004
arr[2] → 1008
...
```

You can verify this:
```cpp
cout << &arr[0] << " " << &arr[1];
```

---

## 🧩 Array Input
```cpp
int n;
cin >> n;
int arr[n];  // works in C++ (variable-length array in some compilers)
for (int i = 0; i < n; i++)
    cin >> arr[i];
```

---

## ⚙️ Multidimensional Arrays

### 1. 2D Array
```cpp
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

Access:
```cpp
cout << matrix[1][2]; // prints 6
```

### 2. Nested Loop Access
```cpp
for (int i = 0; i < 2; i++) {
    for (int j = 0; j < 3; j++) {
        cout << matrix[i][j] << " ";
    }
    cout << endl;
}
```

---

## 🧮 Common Operations

| Operation | Description | Example |
|------------|--------------|----------|
| Traverse | Loop through elements | `for (int i=0; i<n; i++)` |
| Search | Find an element | Linear search |
| Insert | Replace existing element | `arr[pos] = val;` |
| Delete | Not directly possible (use markers) | — |
| Sort | Arrange elements | `sort(arr, arr+n);` |
| Sum | Add all elements | `sum += arr[i];` |

---

## ⚡ Passing Arrays to Functions
Arrays are **[[Passed By Reference]]** (the address is passed).

```cpp
void printArray(int arr[], int size) {
    for (int i = 0; i < size; i++)
        cout << arr[i] << " ";
}

int main() {
    int a[3] = {1, 2, 3};
    printArray(a, 3);
}
```

---
## 🧱Breaking limits
 When taking a input in it doesn't check the array (size || Limits) of it it can be dangerous, it overwrite the next upcoming location like 100, 104, 108 in that place it might crash your system when it over write it 
```cpp\
// example code 
int main () {
  int size = 5;
  int array[size];

  for (int i = 0; i <= size; i++) {
    std::cout << "enter the first number " << i << ":-" ;
    std::cin >> array[i];
  }
  for (int i = 0; i <= size; i++) {
    std::cout << array[i];
  }
  return 0;
}
```

---

## 🧠 Limitations of Arrays
- Fixed size
- No bounds checking (can cause segmentation fault)
- When taking a input in it doesn't check the array (size || Limits) of it it can be dangerous, it overwrite the next upcoming location like 100, 104, 108 in that place it might crash your system when it over write it 
- Difficult to insert/delete elements dynamically
- Not flexible like `std::vector`

---

## 💡 Tips
- Always initialize arrays.
- Prefer `std::array` or `std::vector` in modern C++.
- Don’t exceed array bounds — C++ won’t stop you, but your program might. It can crash your system i experienced it

---

## ⚔️ Array vs Vector
| Feature | Array | Vector |
|----------|--------|---------|
| Size | Fixed | Dynamic |
| Memory | Stack | Heap |
| Initialization | Static | Dynamic |
| Features | Basic | Advanced (push_back, pop_back, etc.) |

---

## 🧾 Summary
- Arrays store multiple values of the same type.
- Indexed from 0.
- Passed by reference to functions.
- Use std::[[Vector]] when size flexibility is needed.

---

Next Chapter :- [[Vector]]

