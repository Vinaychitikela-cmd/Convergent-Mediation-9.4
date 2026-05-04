The configuration dialog consists of two tabs: **Analysis** and **Thread Buffer.**

If the routing of the UDRs (the `udrRoute` command) is left out, the outgoing connection point disappears from the dialog, disabling a connection to a subsequent agent.

_Analysis agent configuration dialog - Analysis tab_

Analysis Tab
------------

The **Analysis** tab consists of the following settings:

**Setting**

**Description**

Code Area

This is the text area where the APL code, used for UDR processing, is entered. Code can be entered manually or imported. There is also a third possibility, which is to set an import command stated to access the generic code created in the APL Code Editor.

Entered code will be color coded depending on the code type, and for input assistance, a pop-up menu is available. See Analysis Agent Syntax Highlighting and Right-click Menu for further information.

Below the text area there are line, column and position indicators, for help when locating syntax errors.

Compilation Test...

Compiles the entered code to evaluate the validity. The status of the compilation is displayed in a dialog. Upon failure, the erroneous line is highlighted and a message, including the line number, is displayed.

Outline

Use this button to display or hide the APL Code Editor Outline navigation panel. The navigation panel provides a view of all the blocks, variables, and methods in an APL code configuration and makes it possible to easily navigate between different types in the APL code. For further information on the Outline navigation panel, see the section, APL Code Editor Outline in Analysis APL Code Editor.

UDR Types

Enables selection of UDR Types. One or several UDR Types that the agent expects to receive may be selected. Refer to Analysis Agent Input and Output Types for a detailed description.

Set To Input

Automatically selects the UDR Type distributed by the previous agent.

For further information about the pop-up menu in the Code Area and the UDR Internal Format browser, see the section Text Editor in Administration and Management in Legacy Desktop.

Thread Buffer Tab
-----------------

The use and settings of private threads for an agent, enabling multi-threading within a workflow, are configured in the Thread Buffer tab. See the section Thread Buffer Tab in [Workflow Template](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD94&title=Workflow%20Template%28old%29&linkCreation=true&fromPageId=352108584) for more information.