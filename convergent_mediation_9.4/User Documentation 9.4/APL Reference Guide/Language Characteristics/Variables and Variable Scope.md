Variables in APL may be either global or local:

*   Global - Declared outside functions and function blocks
    
*   Local - Declared in a function or function block
    

The declaration order of variables is relevant for the initialization in the sense that earlier variables may be used as input to later variables.

**Example - Declaration Order of Global Variables**

The scoping rules are as follows:

*   Global variables are available in all functions and blocks. Note that they cannot be accessed from another agent or by an external APL script.
    
*   All blocks define a separate scope.
    
*   Any _non-anonymous_ block statement (statements within a {} block) defines a scope.
    

**Example - Scope**

'Variable hiding' is not allowed. For instance, if a variable  `myVar`  has been declared in global scope, it is not permitted to declare another variable  `myVar`  anywhere else in the code. 

**Example - 'Variable hiding' not Allowed**

**Example - 'Variable hiding' not Allowed**

**Example - 'Variable hiding' not Allowed**

For the built-in function block variables, such as the `input` variable in the consume block, ‘Variable hiding’ is allowed.

Final Variables
===============

To prevent variables from being changed, the  `final`  keyword is used:

note**Note!**

Only numeric and string types are supported for final variables. **Note!**

Only numeric and string types are supported for final variables. 

Persistent Variables
====================

note

**Note!**

Applicable for batch workflows only.

**Note!**

Applicable for batch workflows only.

All variables are by default reset between workflow activations. However, if a value of a global variable has to be saved between each activation, the persistent keyword can be used. The variable declaration as follows:

Persistent variables are read from the database between initialize and beginBatch and saved between endBatch and deinitialize. Consequently, any assignment to the persistent variable in initialize only works the first time, once you have a persistent value this will overwrite the value from initialize. Like all other variable types, persistent variable names are unique for each agent within a workflow.

note

**Note!**

A persistent variable cannot be altered after it has been entered into the database. It will be kept there until the workflow is removed or the value is overwritten, that is, when the workflow configuration is saved with a new name using the Save As... option.

**Note!**

A persistent variable cannot be altered after it has been entered into the database. It will be kept there until the workflow is removed or the value is overwritten, that is, when the workflow configuration is saved with a new name using the Save As... option.

**Example - Persistent Variables**

The debug output from `initialize` will read zero each time, while the debug output from `beginBatch` will read the actual value.

First time activated (one input batch):

Value in initialize: 0

Value in beginBatch: 1

Fifth time activated (one input batch):

Value in initialize: 0

Value in beginBatch: 5