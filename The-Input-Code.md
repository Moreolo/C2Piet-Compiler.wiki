# The Input C-like Code
The code that our compiler will work on will be a subset of the C language. The exclusions were done to fit our priorities for the extent of our compiler. The C-like code that we work with will have no pointer functions, so also no memory management. As it is a subset of the C language, the parser will also not work with any ambiguity. The C keywords we excluded can be seen below:
* alignas
* alignof
* constexpr
* nullptr
* register
* restrict
* static_assert
* struct
* thread_local
* typeof_unequal
* Any keyword that begins with an underscore

## Code Importing

Code can be imported as #include "hello.c" or as #include "path/to/code.c". Direct C files should be imported and no headers.

## Known limitations
* No precedence is implemented -> Expressions have to be bracketed.
* Only one not-operator can be used in a binary expressions -> Create a variable above with the negated expression.
* No function calls can be used in a binary expression -> Create a variable that takes the return value of the function call.
* Cases cannot be grouped inside a switch statement -> Write individual case statements.
* No operations can be performed inside a function call parameter list, e.g foo(2+3) -> Perform the operation outside of the function call.
* No prefix increments like ++i (but i++ will work) -> Write out the operation like i = i + 1;
* No parsing for *= and /= implemented.