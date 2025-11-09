# 🎯 Scope in C++

## 🧠 What Is Scope?
Scope in C++ defines **where a variable or function can be accessed** within the code.  
In simple words — it’s the region of the program where an identifier (like a variable name) is valid and recognized.

---

## 🧩 Types of Scope in C++

### 1. Local Scope (Block Scope)
Variables declared inside a function, loop, or block `{}` are local.  
They’re destroyed once the block ends.  
Can’t be accessed outside the block.

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10;      // Local to main
    if (true) {
        int y = 5;   // Local to this block
        cout << x + y << endl;  // Works fine
    }
    // cout << y;  // ❌ Error: y is out of scope
}
```

### 2. Global Scope
Declared outside all functions or classes.  
Accessible from any function within the same file (and other files using `extern`).  
Should be used sparingly to avoid naming conflicts.

```cpp
#include <iostream>
using namespace std;

int globalVar = 100;

void display() {
    cout << globalVar << endl;  // Accessible here
}

int main() {
    cout << globalVar << endl;  // Accessible here too
    return 0;
}
```

### 3. Function Scope
Labels in `goto` statements and function parameters have function scope.  
Variables declared inside functions are not visible outside.

```cpp
void test() {
    int a = 10;  // function scope
}
```

### 4. Class Scope
Variables (data members) and methods inside a class belong to class scope.  
Access controlled by access specifiers: `public`, `private`, `protected`.

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    int speed;  // Private: accessible only inside class
public:
    void setSpeed(int s) { speed = s; }
    void showSpeed() { cout << speed << endl; }
};

int main() {
    Car c;
    c.setSpeed(80);
    c.showSpeed();
}
```

### 5. Namespace Scope
Helps group related identifiers and avoid naming conflicts.  
Access using the scope resolution operator `::`.

```cpp
#include <iostream>
namespace School {
    int students = 500;
}

int main() {
    std::cout << School::students << std::endl;
}
```

---

## ⚙️ Scope Resolution Operator `::`
Used to access global or namespace variables when local ones have the same name.

```cpp
#include <iostream>
using namespace std;

int value = 50;  // global variable

int main() {
    int value = 10;  // local variable
    cout << value << endl;    // prints 10 (local)
    cout << ::value << endl;  // prints 50 (global)
}
```

---

## 🔄 Variable Lifetime vs Scope
- **Scope** → where the variable *can be accessed*  
- **Lifetime** → how long the variable *exists in memory*

```cpp
void func() {
    int a = 5;       // scope: inside func
                     // lifetime: until func ends
}
```

---

## ⚡ Summary Table

| Type | Declared | Accessible | Lifetime | Example |
|------|-----------|------------|---------|---------|
| Local | Inside block/function | Within that block | Ends after block | `{ int x = 5; }` |
| Global | Outside all functions | Anywhere in file | Until program ends | `int x = 5;` |
| Function | Inside function | Inside same function | Ends after function | `void f() { int y=3; }` |
| Class | Inside class | Depends on access modifier | While object exists | `class A { int x; };` |
| Namespace | Inside namespace | Using `::` operator | Until program ends | `namespace ns { int a; }` |

---

## 💡 Tips
- Avoid overusing global variables — they’re the programming equivalent of glitter: hard to clean up.  
- Use namespaces or static variables to limit scope safely.  
- Prefer small, controlled scopes for maintainability.  

------------------------------------------------------
Next Chapter - [[Data Modifiers]]
