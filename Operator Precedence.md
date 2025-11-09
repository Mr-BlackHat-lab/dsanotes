# ⚙️ C++ Operator Precedence and Associativity

## 🧠 What Is Operator Precedence?

Operator precedence determines **which operator is evaluated first** in
an expression that has multiple operators.\
Example:

``` cpp
int x = 10 + 2 * 3;  // Multiplication (*) has higher precedence than addition (+)
```

So the result is `x = 10 + (2 * 3) = 16`.

------------------------------------------------------------------------

## 🔁 What Is Associativity?

When two operators have the same precedence, **associativity**
determines the order of evaluation.

Example:

``` cpp
int y = 5 - 2 - 1;  // Left to right
// Equivalent to (5 - 2) - 1 = 2
```

------------------------------------------------------------------------

## 🧩 Operator Precedence Table (Highest → Lowest)

  -----------------------------------------------------------------------------
  Precedence       Operator(s)       Description            Associativity
  ---------------- ----------------- ---------------------- -------------------
  1                `::`              Scope resolution       Left-to-right

  2                `++` `--` `()`    Postfix                Left-to-right
                   `[]` `.` `->`     increment/decrement,   
                                     function call, array   
                                     subscripting, member   
                                     access                 

  3                `++` `--` `+` `-` Prefix                 Right-to-left
                   `!` `~` `*` `&`   increment/decrement,   
                   `sizeof` `new`    unary plus/minus,      
                   `delete`          logical NOT, bitwise   
                                     NOT, dereference,      
                                     address-of, sizeof,    
                                     memory ops             

  4                `.*` `->*`        Pointer-to-member      Left-to-right
                                     operators              

  5                `*` `/` `%`       Multiplication,        Left-to-right
                                     division, modulo       

  6                `+` `-`           Addition, subtraction  Left-to-right

  7                `<<` `>>`         Bitwise shift          Left-to-right
                                     left/right             

  8                `<` `<=` `>` `>=` Relational operators   Left-to-right

  9                `==` `!=`         Equality operators     Left-to-right

  10               `&`               Bitwise AND            Left-to-right

  11               `^`               Bitwise XOR            Left-to-right

  12               `|`               Bitwise OR             Left-to-right

  13               `&&`              Logical AND            Left-to-right

  14               `||`              Logical OR             Left-to-right

  15               `?:`              Conditional / Ternary  Right-to-left

  16               `=` `+=` `-=`     Assignment operators   Right-to-left
                   `*=` `/=` `%=`                           
                   `<<=` `>>=` `&=`                         
                   `^=` `|=`                                

  17               `,`               Comma operator         Left-to-right
  -----------------------------------------------------------------------------

------------------------------------------------------------------------

## 📘 Notes

-   Parentheses `()` can always override precedence.\
-   Be careful with **postfix vs prefix** `++` and `--`.\
-   Avoid overusing chained assignments and mixed operators in one line.
    It's ugly and confusing.\
-   Bitwise operators (`&`, `|`, `^`, `<<`, `>>`) sit right in the
    middle of the table --- they're tricky when combined with logical
    ones (`&&`, `||`).

------------------------------------------------------------------------

## 🧠 Example

``` cpp
#include <iostream>
using namespace std;

int main() {
    int a = 5, b = 3, c = 2;
    int result = a + b * c;   // b*c evaluated first → 3*2=6 → result=5+6=11
    cout << result << endl;

    int x = 10;
    int y = ++x * 2;          // ++x first → x=11 → y=22
    cout << y << endl;

    int z = x > y ? x : y;    // ternary operator (right-to-left)
    cout << z << endl;

    return 0;
}
```

------------------------------------------------------------------------

## ⚡ Summary

-   **Precedence**: Decides *which operator first*.\
-   **Associativity**: Decides *which direction* when precedence is
    equal.\
-   Use **parentheses** when unsure --- they make your intentions
    explicit.

--------------------------------------------------
Next Chapter - [[Scope]]
