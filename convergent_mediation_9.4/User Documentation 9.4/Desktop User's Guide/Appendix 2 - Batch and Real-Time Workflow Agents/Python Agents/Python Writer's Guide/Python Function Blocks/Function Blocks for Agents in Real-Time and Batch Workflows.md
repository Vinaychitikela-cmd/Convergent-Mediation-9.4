The function blocks described in this section can be used in real-time and batch workflows. The available function blocks are:

*   initialize
    
*   execute
    
*   consume
    
*   stop
    
*   deinitialize
    

initialize
==========

This function block initializes resources and state.

The initialize function block is executed once for each invocation of the workflow and enables you to assign, for example, a global variable with an initial value.

note

**Note!**

Avoid reading MIM parameters from within `initialize`. The order by which agents are initialized is undefined and MIM parameters are therefore not necessarily set during the initialize phase.

The udrRoute function cannot be used in the `initialize` block.

**Note!**

Avoid reading MIM parameters from within `initialize`. The order by which agents are initialized is undefined and MIM parameters are therefore not necessarily set during the initialize phase.

The udrRoute function cannot be used in the `initialize` block.

**Example - initialize function block**

execute
=======

note

**Note!**

This function block only applies for the Python collection agents.

**Note!**

This function block only applies for the Python collection agents.

This function block is the main entry point for collection.

**Example - execute function block in a real-time workflow**

**Example - execute function block in a batch workflo**

consume
=======

note

**Note!**

This function block does not apply for the Python collection agent for batch workflows.

**Note!**

This function block does not apply for the Python collection agent for batch workflows.

This function block consumes and processes UDRs that are routed to the agent.

The `consume` function block is executed for each UDR or bytearray passing the agent. Within a `consume` block, validation, modification and routing can be performed. Each UDR or bytearray is referred to by the input variable.

**Example - consume function block**

stop
====

This function block is called when the workflow is about to stop.

note

**Note!**

If you implement this function block, ensure to implement the _stop_ behavior of your code properly by breaking any long running loops etc, that may run after receiving the _stop_ signal. This is because the agent does not automatically break any loops inserted in your code. Your code may also run faster for some workloads when this function block is implemented as your code runs unaltered.

**Note!**

If you implement this function block, ensure to implement the _stop_ behavior of your code properly by breaking any long running loops etc, that may run after receiving the _stop_ signal. This is because the agent does not automatically break any loops inserted in your code. Your code may also run faster for some workloads when this function block is implemented as your code runs unaltered.

**Example - stop function block**

deinitialize
============

This function block is executed right before the workflow stops.

Use the `deinitialize` block to clean and close resources, for instance external connections.

**Example - deinitialize function block**