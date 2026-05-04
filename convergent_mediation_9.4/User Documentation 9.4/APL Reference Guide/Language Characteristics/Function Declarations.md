Functions may be declared and called within the APL code using normal Java syntax.

**Example - Declaring Functions**

To declare functions with no return value, the void keyword should be used.

The Synchronized Keyword
========================

In order to support multi-threading, functions updating global variables within realtime workflows must be made thread-safe. To achieve this, the function name is preceded with the `synchronized` keyword:

**Example - Using the Synchronized Keyword**

It is possible to read global variables from any function block. However, to avoid race conditions with functions updating the global variables, they must only be accessed from within `synchronized` functions.

note

**Note!**

The `synchronized` keyword is ignored when used in batch agents.

**Note!**

The `synchronized` keyword is ignored when used in batch agents.

To declare functions with no return value, the `void` keyword is used.