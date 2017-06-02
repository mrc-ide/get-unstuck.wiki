# Demystify missing symbol error messages

Sometimes you might get an error message that complains of a "Symbol not found" inside a function that *resembles* one of your functions, but the function name also contains a bunch of crazy letters. This is because C++ encodes functions into a low-level assembler name that uniquely identifies the function (remember that functions can be "overloaded" to do multiple things with the same function name, so this unique identifier is necessary). This process is called mangling, and in order to make sense of the error message we need to demangle it. This can be done by typing the command

`c++filt`

followed by the mangled function name into the console, which will then return the demangled function name, giving you more of a clue as to where the bug lies.