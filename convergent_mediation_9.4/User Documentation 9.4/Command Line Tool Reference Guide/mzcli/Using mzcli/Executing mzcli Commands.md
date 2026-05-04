To execute the `mzcli` commands you can either run:

`java -jar mzcli.jar mzcli <options> <command>`

or, omit the `mzcli` :

`java -jar <name of jar file> <options> <command>`

If no <command> is stated, `mzcli` will go into an **interactive** mode session, for example:

`java -jar mzcli.jar [mzcli] --host --port`

You can then run the commands directly without starting them with `java -jar mzcli.jar mzcli --host --port`.

In **non-interactive** mode, the command and its arguments can be stated in the same command, for example:

`java -jar mzcli.jar [mzcli] --host --port <command> [<arguments>]`

**Example - mzcli command creating a system export file**

**Example - mzcli command**

Below are a few examples of how you can use mzcli provided you have done one of the following:

*   configured properties
    
*   created a profile
    
*   entered interactive mode
    

**To list all available workflows:**

**To list only valid workflows:**