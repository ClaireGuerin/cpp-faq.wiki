# The Big C++ FAQ

Welcome to the TRES C++ wiki!

This wiki contains:
- Recommendations on how to get started: which IDE to use, how to automatically run and compile your code, etc.
- A log of common mistakes new learners in C++ tend to make, and how to avoid them.


## Getting started

To write and develop your code, we recommend using the software Visual Studio Code as IDE. It is cross-platform and relatively easy to use.

To automatically run and compile your code, we recommend using yet again a cross-platform language called CMake. CMake will compile your library and executables in the blink of an eye, however complex your scheme is. All you need is a CMakeLists.txt file with the compiling instructions, and your code will be extremely portable! Anyone will be able to download and compile it from scratch, regardless of their OS or settings.

To install both Visual Studio Code and CMake, head [here](https://rugtres.github.io/programming4biologists/getting-started).

## Common mistakes to look out for when coding in C++

### Syntax

#### Trailing `;`

Don't forget the trailing `;` at the end of your lines!  
However, be careful to not add an extra `;` where it's not supposed to be. The following code snippet is **wrong**. Can you spot the error?

```cpp
if (x < 0) ;
    std::cout << "This is true!";
```

> Answer: there shouldn't be a `;` after `if (true)`. Otherwise, the program will understand the statement as empty, and will go on to printing `This is true!` whether or not the condition is met!

#### Using the `const` modifier

Whenever you have a variable that does not change over time, it's best practice to make it a constant with the identifier `const`. For example, `const int x = 4;` will set `x` to `4`, which will ensure that you never accidentally modify it later on in your code. Be careful that you cannot declare a constant variable and *then* assign it a value! You must define the value at declaration time. For instance, this will **not** work:

```cpp
const int x;
x = 4;
```

#### Conditional statements (`if`, `else`)

##### Equality operator

Make sure not to mix-up the assignment operator `=` with the equality operator `==`. The former assigns a value to a variable, while the latter compares two values. The following code does **not** do what is intended. Do you know why?

```cpp
if (x = 10)
    std::cout << "x equals 10!";
```

> Answer: this will always print out that `x equals 10`, regardless of the value assigned to `x` previously. Indeed, by using the assignement operator `=` instead of the equality operator `==`, you indicate to the compiler that the new value for `x` is `10`. Since any number different than `0` is interpreted as `true`, the condition in the if-statement will always be satisfied.

##### Other confusing operators: `&&`, `||`, `&`, `|`

| Code                       | Interpretation                                              | 
|----------------------------|-------------------------------------------------------------|
| `CONDITION1 && CONDITION2` | Check that `CONDITION1` *and* `CONDITION2` are met          |
| `CONDITION1 \|\| CONDITION2` | Check that `CONDITION1` *or* `CONDITION2` (or both) are met |
| `NUMBER1 & NUMBER2` | Bitwise comparison: `1` if bit in `NUMBER1` *and* bit in `NUMBER2` is 1, `0` otherwise          | 
| `NUMBER1 \| NUMBER2` | Bitwise comparison: `1` if bit in `NUMBER1` *or* bit in `NUMBER2` is 1 (or both), `0` otherwise | 

##### Checking whether a variable is between two values

The following code does **not** do what is intended. Do you know why?

```cpp
if (5 < x < 10)
    std::cout << "x is between 5 and 10.";
```

> Answer: the program will print `"x is between 5 and 10."` even if `x` is larger than `10` or smaller than `5`. For instance, if `x = 20`, the compiler will first check whether `5 < x`, which in this case evaluates to `true`. Then, it will evaluate `true < 10`. Since in C++, `true` is `1`, it will therefore evaluate `1 < 10`, which is always true. Similarly, if `x = 2`, `5 < x` evaluates to `false` (`0` in C++), and `0 < 10` is also always true. Therefore, whatever the value of `x`, the compiler will print `"x is between 5 and 10."`.
