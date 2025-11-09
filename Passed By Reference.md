# 🎯 Pass by Reference in C++

## 🧠 What is Pass by Reference?
In **C++**, *pass by reference* means passing the actual variable (not a copy) to a function.  
Changes made to the parameter **affect the original variable**.

---

## 🧩 Syntax

```cpp
void functionName(int &refVar) {
    // modify refVar directly
}
```

When calling the function:
```cpp
int x = 10;
functionName(x);  // passes reference of x
```

---

## ⚙️ Example

```cpp
#include <iostream>
using namespace std;

void changeValue(int &n) {
    n = n * 2;
}

int main() {
    int num = 5;
    changeValue(num);
    cout << num; // Output: 10
    return 0;
}
```

✅ Here, the value of `num` changes because we passed it **by reference**.

---

## 🧩 Pass by Value vs Pass by Reference

| Feature | Pass by Value | Pass by Reference |
|----------|----------------|------------------|
| Data Copied | Yes | No |
| Changes Affect Original? | ❌ No | ✅ Yes |
| Memory Usage | Higher (copy created) | Lower |
| Syntax | `void func(int a)` | `void func(int &a)` |

---

## ⚡ When to Use
- When you need to modify the original variable.
- When passing large objects (like arrays or structs) to avoid copying overhead.
- When returning multiple values via parameters.

---

## 🔁 Reference vs Pointer

| Aspect | Reference | Pointer |
|--------|------------|----------|
| Can be null? | ❌ No | ✅ Yes |
| Requires dereferencing (`*`)? | ❌ No | ✅ Yes |
| Reassignment | Not allowed | Allowed |
| Syntax | `int &ref` | `int *ptr` |

---

## 💡 Example: Swapping Using Reference

```cpp
#include <iostream>
using namespace std;

void swapNums(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 3, y = 7;
    swapNums(x, y);
    cout << x << " " << y; // Output: 7 3
}
```

---

## 🧠 Notes
- Arrays are **always passed by reference** (the array name acts as a pointer).
- Use `const &` when you don’t want to modify the value but still want efficiency.
  
```cpp
void printValue(const int &n) {
    cout << n;
}
```

---

## ⚡ Summary
- Pass by reference allows direct access to the caller’s variable.
- Saves memory and time for large data types.
- Safer than pointers in most cases.

---

Next Chapter :- [[Vector]]
