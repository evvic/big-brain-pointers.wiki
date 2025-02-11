This wiki will go over basics of C++ `lvalues` and `rvalues`

- `lvalues` typically called locator values as they have some sort of location

# Code Examples
## 1
```cpp
int i = 10;
```
- Think of this expression as two parts, the left and right side
  - Typically, the `lvalue` is on the left side of the equals sign
  - And typically, the `rvalue` is on the right side
> Note: the "sides" do not always apply
- In this example
  - Variable `i` is the `lvalue`; it is a variable with a location in memory
  - Then `10` is the `rvalue`; it is a numeric literal with no storage or location
    - Until it is assigned to an `lvalue`
    - **Cannot assign values to `rvalues`** because it has no location
## 2
```cpp
int getValue() {
    return 10;
}

int main() {
   int i = getValue();
}
```
- In this case, `getValue()` returns an `rvalue`; a temporary value
  - It is temporary because the returned int has no location or storage
- The `rvalue` is being stored into the `lvalue`
## 3
```cpp
// returns an lvalue reference
int& getValue() {
    static int value = 10;
    return value ;
}

int main() {
   int i = getValue();
}
```