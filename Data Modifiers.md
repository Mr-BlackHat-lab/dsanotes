# 🔧 Data Modifiers in C++

## 🧠 What Are Data Modifiers?
Data modifiers (or **type modifiers**) in C++ are keywords used to **alter the properties of fundamental data types**, such as their **size, range, or sign**.  
They let you fine-tune how much memory your variable takes and what kind of values it can hold.

---

## ⚙️ List of Type Modifiers
C++ provides the following type modifiers:

- `signed`
- `unsigned`
- `short`
- `long`

These modifiers can be applied to **integer** and **character** data types.

---

## 🧩 Integer Type Modifiers

| Data Type | Typical Size | Range (Approximate) | Description |
|------------|--------------|---------------------|--------------|
| `short int` | 2 bytes | -32,768 to 32,767 | Smaller integer type |
| `unsigned short int` | 2 bytes | 0 to 65,535 | Only positive values |
| `int` | 4 bytes | -2,147,483,648 to 2,147,483,647 | Default integer type |
| `unsigned int` | 4 bytes | 0 to 4,294,967,295 | No negative values |
| `long int` | 4 or 8 bytes | Depends on system | Larger integer type |
| `unsigned long int` | 4 or 8 bytes | Positive only | Extended positive range |
| `long long int` | 8 bytes | -2^63 to 2^63-1 | For very large integers |
| `unsigned long long int` | 8 bytes | 0 to 2^64-1 | Huge positive range |

---

## 🔤 Character Modifiers

| Type | Size | Range | Description |
|------|------|--------|-------------|
| `char` | 1 byte | -128 to 127 | Default character type |
| `signed char` | 1 byte | -128 to 127 | Explicitly signed |
| `unsigned char` | 1 byte | 0 to 255 | Used for raw byte data |

---

## 💾 Floating Point Modifiers
`long` can be applied to floating-point types to increase precision.

| Type | Size | Precision | Description |
|------|------|------------|-------------|
| `float` | 4 bytes | ~7 digits | Single precision |
| `double` | 8 bytes | ~15 digits | Double precision |
| `long double` | 10, 12, or 16 bytes | ~18 digits | Extended precision |

---

## 🧮 Examples

### Example 1: Using `unsigned`
```cpp
#include <iostream>
using namespace std;

int main() {
    unsigned int age = 25;
    cout << age << endl;  // ✅ Works fine
    // age = -5;  // ❌ Error: unsigned can't hold negatives
}
```

### Example 2: `short` and `long`
```cpp
#include <iostream>
using namespace std;

int main() {
    short s = 100;
    long l = 1000000;
    cout << "short: " << s << ", long: " << l << endl;
}
```

### Example 3: `signed` vs `unsigned char`
```cpp
#include <iostream>
using namespace std;

int main() {
    signed char a = -10;
    unsigned char b = 250;
    cout << "Signed: " << (int)a << ", Unsigned: " << (int)b << endl;
}
```

---

## ⚠️ Important Notes
- Using the wrong modifier can cause **data overflow** or **underflow**.
- Avoid mixing signed and unsigned types in the same expression — it can produce **unexpected results**.
- The **actual size** of types may vary depending on the **compiler** and **system architecture** (use `sizeof()` to check).

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Size of long long: " << sizeof(long long) << " bytes" << endl;
    cout << "Size of unsigned int: " << sizeof(unsigned int) << " bytes" << endl;
}
```

---

## 💡 Tips
- Use `unsigned` when you know values can never be negative (like array indices or sizes).  
- Use `long long` when dealing with large integer values.  
- Always check your system’s limits using `<limits>` header:

```cpp
#include <iostream>
#include <limits>
using namespace std;

int main() {
    cout << "Max int: " << numeric_limits<int>::max() << endl;
    cout << "Min int: " << numeric_limits<int>::min() << endl;
}
```

---

## 🧾 Summary Table

| Category | Modifier | Use Case | Notes |
|-----------|-----------|----------|-------|
| Integer | `short`, `long` | Adjust storage size | System-dependent |
| Sign | `signed`, `unsigned` | Control sign behavior | Avoid mixing signed/unsigned |
| Floating | `long` | More precision for floats | Use `long double` for high accuracy |
| Character | `signed`, `unsigned` | Byte manipulation | Useful for ASCII operations |

---

## 🎯 Quick Recap
- Modifiers fine-tune how variables store and represent data.  
- The choice depends on **memory**, **range**, and **precision** needs.  
- Always verify with `sizeof()` and `numeric_limits<>`.  

--------------------------------------------------
Next Chapter - [[Array]]
