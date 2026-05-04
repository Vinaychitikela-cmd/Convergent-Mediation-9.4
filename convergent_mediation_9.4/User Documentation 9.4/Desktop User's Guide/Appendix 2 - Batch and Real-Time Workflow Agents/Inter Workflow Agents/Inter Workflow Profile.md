The Inter Workflow profile defines the storage server used by Inter Workflow forwarding and collection agents. You can configure the profile to use either **Database Storage** or **File Storage**.

For **File Storage**, it is safe to accumulate a large amount of data in the storage server directory. When the initial set of directories has been populated with a predefined number of files, new directories are automatically created to avoid file system performance issues.

The Inter Workflow profile is loaded when you start a workflow that depends on it. Any changes to the profile take effect when you restart the workflow.

note65644aec-7947-40b7-9f90-d3ea0d1ba7ed

**Note!**  
When the Inter Workflow profile uses Database Storage, it stores file payloads as large objects in the database. When using PostreSQL or SAP HANA, these large objects are not removed automatically when Inter Workflow storage records are deleted. We strongly recommend scheduling the **Interwf LOCleaner** system task to perform regular cleanup. For more details, see [https://infozone.atlassian.net/wiki/x/AYAdPw](https://infozone.atlassian.net/wiki/x/AYAdPw).

**Note!**  
When the Inter Workflow profile uses Database Storage, it stores file payloads as large objects in the database. When using PostreSQL or SAP HANA, these large objects are not removed automatically when Inter Workflow storage records are deleted. We strongly recommend scheduling the **Interwf LOCleaner** system task to perform regular cleanup. For more details, see [https://infozone.atlassian.net/wiki/x/AYAdPw](https://infozone.atlassian.net/wiki/x/AYAdPw).

notee543798c-9c93-45be-9683-70695af4b057

**Note!**  
Files collected by an Inter Workflow agent are associated with the specific Inter Workflow profile that was active when they were written. If you later import a new Inter Workflow profile that replaces an existing one (for example, reusing the same profile name with a different key), any files left in storage that belong to the old profile will remain on disk but will no longer be reachable through the new profile configuration.

**Note!**  
Files collected by an Inter Workflow agent are associated with the specific Inter Workflow profile that was active when they were written. If you later import a new Inter Workflow profile that replaces an existing one (for example, reusing the same profile name with a different key), any files left in storage that belong to the old profile will remain on disk but will no longer be reachable through the new profile configuration.

Configuration
-------------

To create a new Inter Workflow profile configuration, click the **Configuration → New Configuration** in the upper part of the Desktop window, and then select **Inter Workflow Profile** from the menu.

The Inter Workflow profile configuration contains the following settings:

_InterWorkflow Profile with Database Storage configuration_

_InterWorkflow Profile with File Storage configuration_

The contents of the menus in the menu bar may change depending on which configuration type is opened. The Inter Workflow profile uses the standard menu items and buttons that are visible for all configurations, and these are described in Configuration View

The **External References** button in the menu bar is specific to Inter Workflow profile configurations.

**Button**

**Description**

Select this menu item to enable External References in an agent profile field. For further information, see the section Enabling External References in an Agent Profile Field in External Reference Profile.

The Inter Workflow profile configuration contains the following settings:

**Setting**

**Description**

**Available when..**

Storage Type

From the drop-down list, select either File Storage or Database Storage.

Using Database Storage means that a database will be used as storage instead of the EC file system. When choosing this option, several new fields will be displayed.

Always available

Database Profile

Click **Browse** to select the Database Profile you want to use for the Inter Workflow Profile.

note8de27c6c-1d63-4840-99cd-e7c0e97b0179

**Note!**  
Currently, the SQL storage only supports PostgreSQL, SAP HANA, and Oracle databases.

**Note!**  
Currently, the SQL storage only supports PostgreSQL, SAP HANA, and Oracle databases.

Database storage is configured

Connection Pool Size

Specify the number of simultaneous connections for communication to the database. This value determines the size of the connection pool used by Interworkflow agents when accessing the database. Adjust the size based on the expected load and concurrency needs of your solution.

Database storage is configured

Show SQL Statement

When you select **Database Profile**, this button will print the SQL statements needed to create the tables and indexes required for the Inter Workflow Profile. You can copy and paste this into your database management software.

note33f4aa1b-58d4-437f-9b9a-588baf12b725

**Note!**  
You will have to copy the SQL script generated in the text box to create the PostgreSQL, SAP HANA, or Oracle tables on their own in the database listed in the Database profile. The Inter Workflow profile will not automatically create the tables for you.

**Note!**  
You will have to copy the SQL script generated in the text box to create the PostgreSQL, SAP HANA, or Oracle tables on their own in the database listed in the Database profile. The Inter Workflow profile will not automatically create the tables for you.

Database storage is configured

Copy to Clipboard

This button will copy the text in the text area below, which was generated by the “Show SQL Statement” button, to the clipboard on your computer.

Database Storage is configured

Root Directory

The directory's absolute pathname on the storage handler where the temporary files will be placed.

If this field is greyed out with a stated directory, it means that the directory path has been hard-coded using the `mz.present.interwf.storage.path` property. This property is set to `false` by default.

**Example - Using the mz.preset.interwf.storage.path property**

To enable the property and state the directory to be used:

To disable the property:

For further information about all available system properties, see [https://infozone.atlassian.net/wiki/x/Qev8F](https://infozone.atlassian.net/wiki/x/Qev8F).

File Storage is configured

Storage Host

From the drop-down list, select either Automatic or an activated EC group.

Using Automatic means that the storage will use the EC Group where the first workflow accessing this profile is started. Following workflows using the same profile will use the same EC Group for storage until the first workflow accessing the profile is stopped. The EC Group where the next workflow accessing this profile is started will then be used for storage. The location of the storage will therefore vary depending on the start order of the workflows.

**Example - Automatic storage host**

Below is an example of a scenario where Automatic is used as a storage host with the following setup:

*   Workflow 1 is running on EC Group 1 with the Inter Workflow Forwarding agent
    
*   Workflow 2 is running on EC Group 2 with the Inter Workflow Collection agent
    

1.  Workflow 2 is started.
    
    EC Group 2 is used for storage  
     
    
2.  Workflow 1 is started.
    
    EC Group 2 is still used for storage.  
     
    
3.  Workflow 1 is stopped.
    
    EC Group 2 is still used for storage.  
     
    
4.  Workflow 2 is stopped.
    
    No EC Group is used for storage.  
     
    
5.  Workflow 1 is started.
    
    EC Group 1 is used for storage.
    

note52a5f2b6-3a85-4074-b32e-2647bfa59da8

**Note!**  
The workflow must be running on the same EC as its storage resides. If the storage is configured to be  Automatic, its corresponding directory must be a shared file system between all the EC Groups.

**Note!**  
The workflow must be running on the same EC as its storage resides. If the storage is configured to be  Automatic, its corresponding directory must be a shared file system between all the EC Groups.

Always available

Max Bytes

An optional parameter stating the limit of the space consumed by the files stored in the Root Directory or Database. If the limit is reached, any Inter Workflow forwarding agent using this profile will abort.

Always available

Max Batches

An optional parameter stating the maximum number of batches stored in the Root Directory or Database. If the limit is reached, any Inter Workflow forwarding agent using this profile will abort.

Always available

Compress intermediate data

Select this checkbox if you want to compress the data sent between the Inter Workflow agents.

The data will be compressed into \*.gzip format with compression level 5.

Always available

Named MIMs

A list of user-defined MIM names with no values assigned. They are populated with existing MIM values from the Inter Workflow forwarding agent. This way, MIMs from the forwarding workflow can be passed on to the collecting workflow.

Always available