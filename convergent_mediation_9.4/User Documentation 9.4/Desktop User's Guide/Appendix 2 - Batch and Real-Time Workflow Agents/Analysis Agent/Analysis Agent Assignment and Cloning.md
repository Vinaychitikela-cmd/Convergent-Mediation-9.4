All agents handling UDRs forward UDR references on all outgoing links from the agent, that is, the same instance of the UDR is referred to from all agents in a workflow. This is accepted if all agents only _read_ the UDR content. If an agent _alters_ the content, it effectively alters the content for all other agents that receive the UDR. To avoid this behavior, the UDR must be cloned. Refer to the following examples for more information.

note

**Note!**

Cloning is a costly operation in terms of performance, therefore it must be used with care.

**Note!**

Cloning is a costly operation in terms of performance, therefore it must be used with care.

**Example - Analysis agent assignment and cloning, case 1**

_Assignment case 1_

In this example, you want to alter the UDR in the Analysis agent and send it to Encoder\_1, while still sending its original value to Encoder\_2. To achieve this, the UDR must be cloned. The following code creates, alters, and routes a cloned UDR on r\_2 and leaves the original UDR unchanged.

text

Note that `input` is a built-in variable in APL, and must be used for all UDRs entering the agent.

**Example - Analysis agent assignment and cloning, case 2**

An alternative solution to the one presented in the previous example is to clone the UDRs in an Analysis agent and then route the UDRs to another Analysis agent in which amendment is performed.

_Assignment case 2_

Configurations in the Analysis\_1 agent:

text

The incoming UDR is cloned and the clone is routed on to r\_3. After that the original UDR can be altered and routed to r\_2.