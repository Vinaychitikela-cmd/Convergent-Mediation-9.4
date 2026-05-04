To open the Configuration screen, click the **Configuration** button on the top menu bar. This is the interface where you create and manage configurations.

_Configuration view_

This view has two sections:

*   **Display List** – The left side of the **Configuration** screen shows the Main option that displays all available configurations in the system, and the existing, committed workflow packages in the **Workflow Packages** section. If you select a workflow package, the **Browser** displays the content of the selected package and if you want to display all configurations regardless of workflow package, click the **Main** menu item. At the bottom of this section you can click the **Create package** button to create workflow packages. See Workflow Packages for more information.
    

*   **Configurations Browser** – In the Configuration Browser you can create, manage, delete, and rename the configurations in the system if you have selected **Main** in the **Display List**. 
    

Configuration Browser
---------------------

The configurations can be either profiles that belong to specific agents, common profiles, or other types such as Event Notification or APL Collection Strategies. See Configuration Types for more information.

**Option/Value**

**Description**

Selection Checkbox

Select the checkbox for those configurations that you want to perform actions for. See [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Table-Actions-with-Configuration(s)-Selected](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Table-Actions-with-Configuration\(s\)-Selected) below for more information.

Name

Displays the name of the configuration.

Valid

Displays the validity of the configurations. Fields are automatically validated in agents and other core functionality.

Encrypted

Displays the encryption status of the configuration.

Locked

Shows if the configuration is locked or not.

Permission

Displays the permissions granted to the current user of the configuration. Permissions are shown as **R** (Read), **W** (Write), and **X** (eXecute). If the configuration is encrypted, an **E** is also added. 

Owner

Displays the username of the user that created the configuration. The owner can:

*   Read, modify (write), and execute the configuration
    
*   Modify the permissions of user groups to read, modify, and execute the configuration.
    

Modified date

Displays the date when the configuration was last modified.

Subfolders in the Configuration Browser
---------------------------------------

noteaa3d8b77-14ca-4ddf-9436-6ab7c7409522

**Note!**

Subfolders in this context are visual representations of areas that you have partitioned to keep your configurations. They are meant to make your configuration browser look neat and tidy. They do not represent actual subfolders.

**Note!**

Subfolders in this context are visual representations of areas that you have partitioned to keep your configurations. They are meant to make your configuration browser look neat and tidy. They do not represent actual subfolders.

You can enable subfolders to allow you to sort your configurations within your folders, making it easier to maintain larger implementations. To enable subfolders, you must set the property `mz.subfolder.enabled` to `true` in the `platform.conf file`. See Platform Properties for more information on how to set the property.

To create subfolders, you must use the valid separators in the folder name when creating a new folder, like the folder names “sftp\_coll” and “cipher\_sftp\_coll” shown on the image above. When subfolders are created, configurations are sorted into subfolders determined by the separator used in the folder name.

The only valid separators in a folder name are "\_" or "-". If any other character is used as a separator the folder will not appear with subfolders.

Table Action Bar
----------------

The table action bar is located on top of the **Browser** and clicking the ellipsis button next to the **New Configuration** button. The actions available change depending on if you have selected the checkbox for any configuration(s) or not.

_Table Action Bar with no configurations selected_

_Table Action Bar with configuration(s) selected_

Table Actions with No Configurations Selected
---------------------------------------------

When no configurations are selected, the table action bar contains the following actions:

**Action**

**Description**

Filter

Click this button to open the **Filter** dialog where you can select which configuration types you want to view.

Search

This is a free text search box that you can use to search for specific workflow configurations that match the entered text. 

New Configuration

Click this button to open the **Configurations** dialog where you can select which type of configuration you want to create.  

The configurations have a common set of buttons, see Common Configuration Buttons, and some have specific buttons that are described in the documentation for each configuration. 

New Folder

Click this button to create a new folder to save your configurations in. 

_The New Folder dialog_

note1ac7bdf7-21c8-4674-b6cd-3527e3221076

**Note!**

The maximum allowed length for a folders name is 40 characters.

**Note!**

The maximum allowed length for a folders name is 40 characters.

Refresh

Click this button to refresh the list of configurations. 

Expand All

Open all configurations in the table to display their full contents.

Collapse All

Close all expanded configurations, showing only the main entries.

Documentation Generator

Generate an automated documentation, see Documentation Generator for more information.

Keyboard Shortcuts

Click this button to open the **Configurations - Keyboard shortcuts** dialog. Click anywhere outside the dialog to close it.

Table Actions with Configuration(s) Selected
--------------------------------------------

When selecting the checkbox for one or more configurations, the table action bar is populated with different actions you can do for the configuration(s). The menu options may differ depending on whether a folder, configuration, or worfklow package is selected.  

The available actions are: 

**Action**

**Description**

Clear selection(s)

Click this button to clear the selection of configurations. The table action bar shows the default actions.

Delete

Select this option to delete the selected configuration(s). The configuration cannot be deleted if it is referenced by another configuration.

Deleted configurations can be restored with the Configuration Tracer.

Rename

Select this option to change the name of the selected configuration or folder. 

_Rename configuration dialog_

Encrypt

Click this button to open the **Encrypt configurations** dialog where a password can be provided thus securing the configuration from unauthorized access. This button is disabled if you have selected a checkbox for a folder.

_Encrypt configurations dialog_

Decrypt

Click this button to open the **Decrypt configurations** dialog where the encryption password can be provided giving access to the configuration. This button is disabled if the selected configuration is not encrypted.

_Decrypt configurations dialog_

Properties

Click this button and select the option **Properties** to open the **Properties** dialog where you can configure the properties for the selected configuration. This button is disabled if you have selected a folder or multiple configurations. See[https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Configuration-Properties](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Configuration-Properties) below for more information.

Documentation

Select this option to launch the **Documentation** dialog for the selected configuration. See [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Documentation](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Documentation) below for more information.

Right-Click Menu
----------------

In this section, the different options available in the right-click menu of the Configuration View are described. Note that some of the options have keyboard shortcuts - these are listed in grey color according to the operating system. The menu options may differ depending on whether a folder, configuration, or worfklow package is selected.

Right-click a configuration and select one of the following options:

**Option**

**Description**

View Configuration

Select this option to view the configuration.

Edit Configuration

Select this option to edit the configuration.

Cut

Select this option to put the configuration on the clipboard to move the configuration to another location. Select the menu option **Paste** in the folder where the configuration should be stored.

This option is not applicable if the configuration is locked when the configuration is being edited.

Copy

Select this option to put one or more configurations on the clipboard to copy the configurations to another location. Select the menu option **Paste** in the folder where the copied configurations should be stored.

Paste

Select this option to store configurations that have been cut or copied to the clipboard in the selected folder.

Delete

Select this option to delete the selected configuration(s). The configuration cannot be deleted if it is referenced by another configuration.

Deleted configurations can be restored with the Configuration Tracer.

Rename

Select this option to change the name of the selected configuration or folder.

_Rename configuration dialog_

Encrypt

Select this option to encrypt the selected configurations. This button is disabled if you have selected a folder.

_Encrypt configurations dialog_

Decrypt

Select this option to decrypt the selected configurations. This button is disabled if the selected configuration is not encrypted.

_Decrypt configurations dialog_

Properties

Select this option to launch the **Properties** dialog for the selected configuration. See [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Configuration-Properties](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Configuration-Properties) for more information.

Documentation

Select this option to launch the **Documentation** dialog for the selected configuration. See [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Documentation](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352137286/Configuration+View#Documentation) for more information.

Configuration Properties
------------------------

To open the **Configuration Properties** dialog, select the checkbox for the configuration you want to set properties for and click the ellipsis button in the table action bar, or right-click the configuration, and select **Properties**. This dialog has four different tabs; **Basic**, **Permission**, **Reference**, and **History**.

### The Basic Tab

The **Basic** tab is the default tab in the **Properties** dialog.

_The Basic tab_

It contains the following information:

**Setting**

**Description**

Name

Displays the name of the configuration.

Type

Displays the type of configuration.

Key

Displays the internal key used to identify the configuration.

Folder

Displays the name of the folder in which the configuration is located.

Version

Displays the version number of the configuration, see the History tab for further information about the different versions.

Permissions

Displays the permissions granted to the current user of the configuration. Permissions are shown as **R** (Read), **W** (Write), and **X** (eXecute). If the configuration is encrypted, an **E** is also added. For further information about permissions, see the Permissions Tab section.

Owner

Displays the username of the user that created the configuration. The owner can:

*   Read, modify (write), and execute the configuration
    
*   Modify the permissions of user groups to read, modify, and execute the configuration.
    

Modified by

Displays the user name of the user that made the last modifications to the configuration.

Modified

Displays the date when the configuration was last modified.

If you want to use the information somewhere else you can highlight the information and press CTRL+C/CMD+C to copy the information to the clipboard.

### The Permission Tab

The **Permission** tab contains settings for what different user groups are allowed to do with the configuration.

_The Permission tab_

As access permissions are assigned to user groups, and not individual users, it is important to make sure that the users are included in the correct user groups to allow access to different configurations.

**R**

**W**

**X**

**E**

**Permission Description**

R

\-

\-

\-

Allowed only to view the Configuration, given that the user is granted access to the application.

\-

W

\-

\-

Allowed to edit and delete the Configuration.

\-

\-

X

\-

Allowed only to execute the Configuration.

R

W

\-

\-

Allowed to view, edit, and delete the Configuration, given that the user is granted access to the application.

\-

W

X

\-

Allowed to edit, delete, and execute the Configuration.

R

\-

X

\-

Allowed to view and execute the Configuration, given that the user is granted access to the application.

R

W

X

\-

Full access.

\-

\-

\-

E

Encrypted.

### The Reference Tab

The **Reference** tab contains information about which other configurations that the current configuration refers to, and which other configurations that the current configuration is referenced by.

_The Reference tab_

The **Reference** tab contains two sub-tabs: **Used By**, which displays all the configurations that use the current configuration, and **Uses**, which displays all the configurations that the current configuration uses.

If you want to edit any of the configurations, you can double-click the configuration to open it for editing.

References update only when you save the workflow. Unsaved changes do not appear in the reference display.

### The History Tab

The **History** tab contains version information for the configuration.

_The History tab_

In the table, the following columns are included:

**Column**

**Description**

Version

Displays the version number.

Modified Date

Displays the date and time when the version was saved.

Modified By

Displays the user name of the user that saved the version.

Comment

Displays any comments for the version.

If you want to clear the configuration’s history, click the **Clear Configuration History** button. The version number is not affected by this.

Documentation
-------------

To open the **Documentation** dialog, right-click a configuration and select **Documentation**.

In this dialog, you can provide information on the selected configuration, for example, a description and the purpose of the configuration. You can use markdown syntax if preferred. The text entered is then included in the automated documentation that you can generate using the Documentation Generator tool. When you have completed the text, click **OK** to save. See Documentation Generator for more information.