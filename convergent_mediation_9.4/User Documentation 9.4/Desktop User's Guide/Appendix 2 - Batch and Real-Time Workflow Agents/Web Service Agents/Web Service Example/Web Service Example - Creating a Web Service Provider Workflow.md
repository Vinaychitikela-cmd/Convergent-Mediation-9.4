A Web Service Provider workflow consists of a Web Service Provider agent (collection), and an Analysis agent. The Web Service Provider agent routes UDRs, that are of the type WSCycle\_charge, to the Analysis agent. The Analysis agent then routes the UDRs, carrying a response, back to the Web Service Provider agent.

Configuring the Agents
----------------------

1.  In the Workflow Editor, open the configuration views of both agents.
    
2.  In the Web Service Provider configuration dialog, click the **Browse...** button.
    
    The Configuration Selection dialog opens.
    
3.  Select `example` and click OK.
    
    In the Web Service profile text box, `example.charge` will appear.
    
4.  Set the **Workflow Response Timeout** to 3000 ms.
    
5.  In the **HTTP** tab, assign the HTTP Address with a value by clicking on the **Extract Profile Settings** button.
    
6.  Click **OK**.
    
7.  In the Analysis configuration view, enter the following APL code:
    
    text
    
    The APL code first verifies that the UDRs that enter the workflow are of the WSCycle\_charge type. If so, the UDRs are cast from the abstractWScycle type to the WSCycle\_charge type.
    
8.  Click on the **Compilation Test** button.
    
    If the compilation fails, check that the name of the folder in which you saved the WS profile is the same as in the path that the APL code specifies.
    
9.  Click on the **Set To Input**.
    
10.  Click **OK**.