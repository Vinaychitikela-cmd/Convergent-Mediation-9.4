falsetruefalsetruetruetruetruefalse

This page describes the Unit Test configuration.

 Prerequisites
==============

The reader of this information should be familiar with:

*   UDR structure and contents
    
*   Analysis Programming Language
    
*   Python Programming Language
    

Unit Test Configuration
=======================

Use the Unit Test configuration to write unit tests for APL code in Python code language. Use the Unit Test Runner Task Agent to run the unit tests. The agent is described in Appendix 3 - Task Workflow Agents.

_Unit Test configuration_

Enter code in the code area. Below the text area there are line, column and position indicators to help you find syntax errors.

For information on how to import code into the code editor, see Importing Code.

Function Blocks
---------------

Unit Test code is divided into different function blocks that serve as execution entry-points. The Unit Test contains `initialize`, `denitialize`, and `test` function blocks. If a function block begins with "`test`" it is a test function block.

A simple test to illustrate how it works below. We create a en error in the initialize block, then we have the actual test where we find the log id from the log, and at last we remove the log entry in the deinitialize block.

**Example**

py

  

Internal Unit Test Functions
----------------------------

For the internal Unit Test functions see Unit Test Functions.

Toolbar
-------

The toolbar includes the following options:

**Option**

**Description**

New

Creates a new Unit Test configuration in a new tab. You can only create a configuration of the same kind as the one in the tab you are working in.

Open

Opens a saved configuration that is visible in a new tab. You can only open a configuration of the same kind as the one in the tab you are working in.

Save

Saves the configuration.

After you click Save, a dialog box opens. In the **Version Comment** text box, you can enter a description of the changes that you have made, then click **OK**. 

Save As

Select to save the configuration with a new name. You can only use a-z, A-Z, 0-9, "-" and "\_" to name a configuration.

After you click Save As, a dialog box opens. Select in which folder to save the configuration. In the **Version Comment** text box, you can enter a description of the changes that you have made, then click **OK**. 

Permissions

Set the owner of the configuration as well as Read, Write and Execute permissions for the groups accessing the configuration. 

Validate

Validates the current Unit Test code. The status of the validation is displayed in a dialog. Upon failure, the erroneous line is highlighted and a message, including the line number, is displayed.

References

Select to see the **Reference Viewer** listing references to and from the active configuration. The **Reference Viewer** includes the following tabs:

*   **Used By**: Displays a list of other configurations that refer to the configuration. For example: a workflow group that refers to a workflow.
    
*   **Uses**: Displays a list of other configurations that the configuration refers to. For example: a workflow configuration that refers to a specific profile.
    
*   **Access:** Displays the group of users that may access the configuration, and the user that created (owns) the configuration.
    

History

Displays a drop-down list with file changes in the lower section of the window. If a file is selected, comments related to the file change are displayed.

Config Diff

Compare any difference with versions of Unit test configuration.

See [Config Diff](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352083079/Unit+Test#Configuration-Diff) for more information.

Undo

Select this option to undo your last action.

Redo

Select this option to redo the last action you "undid" with the Undo option.

Cut

Cuts your selection and copies it to the clipboard.

Copy

Copies selection to the clipboard.

Paste

Pastes the clipboard contents.

Find

Displays a dialog where you can search for text and, if required, replace it.

Find Again

Repeats the search for the last string entered in the Find dialog.

Unit Test Code Editor Assistance
--------------------------------

To provide assistance when writing code in the Unit Test code area, there are several features in place:

Syntax Highlighting - Different parts of the code are color coded according to type

Right-Click Menu - A menu which provides editor options

Code Completion - Code Completion which helps you to write Unit Test code in the Code Editor by providing context-sensitive proposals.

Code Editor Outline - An outline navigation panel to make it easier to navigate in a Unit Test code configuration

For further information, see Python Code Editor Assistance.

Code Editor Outline
-------------------

To make it easier to navigate in a Unit Test code configuration, there is an Outline navigation panel to the right of the Code Editor.

The Code Editor Outline provides a view of all the blocks, variables and methods in a Unit Test code configuration and makes it possible to easily navigate between different types in the Unit Test code. The entries in the navigation panel are automatically updated as you make valid entries in the Code Editor.

You can also filter what you want to display in the Outline navigation panel. You can search for a specific block, variable, or method using the free text field, or by selecting one of the quick filter buttons:

b

Click to display or hide the blocks within the Unit Test code configuration displayed in the Code Editor.

v

Click to display or hide the variables within the Unit Test code configuration displayed in the Code Editor.

m

Click to display or hide the methods within the Unit Test code configuration displayed in the Code Editor.

The Outline navigation panel can be hidden or visible. By default, it is visible and all the elements are displayed. To hide or display the navigation panel, click the vertical **Outline** button to the right of the Code Editor.

Configuration Diff
------------------

If you want to compare the current version of an Unit test configuration with a previous version of the same configuration, you can use **Configuration Diff** to compare the two versions side by side.

To view the **Configuration Diff** pop-up, click the **Configuration Diff** menu button of the Unit test configuration.

You can navigate through the differences by scrolling both panes in parallel using the scroll bar to the right of either pane. If you want to scroll through each pane separately, hover over the pane that you want to scroll through, and use the scroll wheel on your mouse.

If you want to skip through each difference in the panes, you can use the navigation buttons: **Previous**, **Next** and **Refresh**, which are described below.

**Setting**

**Description**

History

To select a different version of the same configuration, use the drop-down box to select the version you want to display.

You can also display and view encrypted configurations. If you select an encrypted configuration, you are prompted to enter the relevant password to decrypt the configuration.

Previous

Click this button to skip to the previous difference in the configurations. The previous difference is highlighted in green.

Next

Click this button to skip to the next difference in the configurations. The next difference is highlighted in green.

Refresh

Click this button to display the updated version of the configuration. Configurations are not locked when you display them in Configuration Diff. If another user has modified and saved a configuration that you are viewing in this tool, you can click this button to view the latest updated version.