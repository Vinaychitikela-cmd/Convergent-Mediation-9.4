Dynamic functions enable you to dynamically call an agent, a plug-in, or a generic APL function by name.

The following Dynamic Functions described here are:

1

dynamicCall
===========

The `dynamicCall` function calls a user defined APL function.

arguments )\]\]>

**Parameter**

**Description**

`handler`

The handler that is returned by `dynamicImport`, `dynamicPlugin` or `dynamicCompile`. If the handler is set to `null`, the functions that are defined in the agent are used.

`functionName`

The name of the function to call

`arguments`

A list of arguments to pass to the called function. To call a function that requires no argument, use either `null` or an empty list.

Returns

Either the result of the executed function,or `null`, if the function returns void

**Example - Using dynamicCall to call an agent defined function**

args = listCreate(any); dynamicCall(null, "testA", args); listAdd(args, "HelloWorld"); dynamicCall(null, "testB", args); listAdd(args, 21); int result = (int) dynamicCall(null, "testC", args); debug(result); } void testA() { debug("testA called"); } void testB(string b) { debug("testB("+b+") called"); } int testC(string b, int c) { debug("testC("+b+", "+c+") called"); return c\*2; } \]\]>

**Example - Using dynamicCall to call a plugin function**

.apl.MyPluginExecutor"); } consume { // // Dynamic Call to call a plugin function // list arguments; listAdd(arguments, 1024); dynamicCall(plugin, "myPluginExposedFunction", arguments); }\]\]>

**Example - Using dynamicCall to Call an APL Code Defined Function**

arguments; listAdd(arguments, "HelloWorld"); dynamicCall(aplCode, "myHelloFunc", arguments); }\]\]>

**Example - Using dynamicCall to call a dynamically compiled function**

dynamicCompile
==============

The `dynamicCompile` function dynamically compiles APL Code and returns a handler that is used together with `dynamicCall`.

**Parameter**

**Description**

`aplCode`

The APL Code to be compiled

Returns

Handler to use together with `dynamicCall`

**Example - Using dynamicCompile**

dynamicImport
=============

The `dynamicImport` function imports generic APL Code.

The command returns a handler that is used together with `dynamicCall`.

note

**Note!**

Use this function only during initialization of workflow.

**Note!**

Use this function only during initialization of workflow.

**Parameter**

**Description**

`confName`

The configuration name of APL Code to import.

Returns

Handler to use together with `dynamicCall`.

**Example - Using dynamicImport**

dynamicPlugin
=============

The `dynamicPlugin` function initializes a DTK APL plug-in. For further information, see APL Plugins in the Development Toolkit User's Guide .

The command returns a handler that you use together with `dynamicCall`.

note

**Note!**

Use this function only during initialization of workflow.

**Note!**

Use this function only during initialization of workflow.

**Parameter**

**Description**

`classOrFunctionName`

The name of plug-inclass implementing `DRAPLExecutor`, or a function name that is defined by the plug-in

Returns

A handler that you use together with `dynamicCall`

**Example - Using dynamicPlugin**

.apl.MyPluginExecutor"); // // Initialize DTK plugin - Using exposed function name // plugin2 = dynamicPlugin("myPluginExposedFunction"); }\]\]>