The function blocks described in this section only apply for Python agents in real-time workflows. The available function blocks are:

*   timeout
    
*   stopInput
    

timeout
=======

This function block is called when using the `setTimeout` function.

UDRs may be routed in a `timeout` function block. When possible, always route to an asynchronous route from the `timeout` function block.

**Example - timeout function block**

text

stopInput
=========

note

**Note!**

This function block only applies for the Python collection agent.

**Note!**

This function block only applies for the Python collection agent.

This function block is called when the workflow does not want the collector to produce any more data.

**Example - stopInput function block**