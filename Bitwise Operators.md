# Bitwise Operators in C++

## 🧠 Introduction

Bitwise operators in C++ are used to perform operations on **individual
bits** of integer data types.\
They're mainly used in: - Low-level programming\
- Optimization\
- Cryptography and compression\
- Bit manipulation tasks

------------------------------------------------------------------------

## ⚙️ Types of Bitwise Operators

### 1. `&` (Bitwise AND)

-   Compares each bit of two numbers.
-   Bit is set to 1 if **both** bits are 1.\

``` cpp
5 & 3 → 101 & 011 = 001  // Result = 1
```

------------------------------------------------------------------------

### 2. `|` (Bitwise OR)

-   Bit is set to 1 if **either** bit is 1.\

``` cpp
5 | 3 → 101 | 011 = 111  // Result = 7
```

------------------------------------------------------------------------

### 3. `^` (Bitwise XOR)

-   Bit is set to 1 if **only one** bit is 1 (not both).\

``` cpp
5 ^ 3 → 101 ^ 011 = 110  // Result = 6
```

------------------------------------------------------------------------

### 4. `~` (Bitwise NOT)

-   Flips every bit.\
-   Works as: `~x = -(x + 1)` in signed integers.\

``` cpp
~5 → if 5 = 00000101, then result = 11111010  // -6
```

------------------------------------------------------------------------

### 5. `<<` (Left Shift)

-   Shifts bits to the left and fills zeroes on the right.\
-   Each shift left multiplies by 2.\
-  a * 2^b

``` cpp
5 << 1 → 101 → 1010  // Result = 10
```

------------------------------------------------------------------------

### 6. `>>` (Right Shift)

-   Shifts bits to the right and discards bits shifted out.\
-   Each shift right divides by 2.\
-  a / 2^b

``` cpp
5 >> 1 → 101 → 10  // Result = 2
```

------------------------------------------------------------------------

## 🧩 Example Code

``` cpp
#include <iostream>
using namespace std;

int main() {
    int a = 5, b = 3;
    cout << (a & b) << endl;  // AND → 1
    cout << (a | b) << endl;  // OR  → 7
    cout << (a ^ b) << endl;  // XOR → 6
    cout << (~a) << endl;     // NOT → -6
    cout << (a << 1) << endl; // Left Shift → 10
    cout << (a >> 1) << endl; // Right Shift → 2
    return 0;
}
```

------------------------------------------------------------------------

## 📘 Applications

-   Data compression\
-   Cryptography\
-   Low-level hardware programming\
-   Bit masking, toggling, and flag handling\
-   Competitive programming optimization

------------------------------------------------------------------------

## ⚠️ Important Notes

-   Only works on integers (not floating points).\
-   Right-shift on signed numbers may depend on compiler
    (implementation-defined).\
-   Faster than arithmetic operations for specific bit manipulations.

------------------------------------------------------------------------

## 📊 Summary Table

  Operator   Meaning       Example    Result
  ---------- ------------- ---------- --------
  `&`        Bitwise AND   `5 & 3`    `1`
  `|`        Bitwise OR    `5 | 3`    `7`
  `^`        Bitwise XOR   `5 ^ 3`    `6`
  `~`        Bitwise NOT   `~5`       `-6`
  `<<`       Left Shift    `5 << 1`   `10`
  `>>`       Right Shift   `5 >> 1`   `2`


----------------------------------------------------------------------
Next  chapter - [[Operator Precedence]]