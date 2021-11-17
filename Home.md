# The Big C++ FAQ

Welcome to the TRÊS C++ wiki!

This wiki contains:
- Recommendations on how to get started: which IDE to use, how to automatically run and compile your code, etc.
- A log of common mistakes new learners in C++ tend to make, and how to avoid them.


## Getting started

To write and develop your code, we recommend using the software Visual Studio Code as IDE. It is cross-platform and relatively easy to use.

To automatically run and compile your code, we recommend using yet again a cross-platform language called CMake. CMake will compile your library and executables in the blink of an eye, however complex your scheme is. All you need is a CMakeLists.txt file with the compiling instructions, and your code will be extremely portable! Anyone will be able to download and compile it from scratch, regardless of their OS or settings.

To install both Visual Studio Code and CMake, head here.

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