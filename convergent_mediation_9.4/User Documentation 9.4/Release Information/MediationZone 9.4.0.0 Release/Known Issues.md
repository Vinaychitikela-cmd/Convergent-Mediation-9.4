In MediationZone 9.4, there are the following known issues:

Installation and Upgrade Issues
===============================

### Unable to Change Platform Database After Installation

It is not possible to change platform database after the installation is completed which used to be a feature that available since 8.x. This issue will be fixed in future releases.

### Error Occurs When Performing Multiple Installations on a Host with Different UNIX User IDs

The `/tmp/syslog/syslog-debug.log` file is created when a host machine contains an MZ 9 installation. This file will be overwritten by any subsequent MZ 9 installations that are performed on the same host machine with a different UNIX user ID. However, the attempt to overwrite this file will fail and cause errors to the subsequent installations.

To solve this issue, modify the `platform.xml` file setting by using the `mzsh topo open platform` command. Edit the `platform.xml` file, and change the directory to use another directory using the following command: `<property name="mz.syslog.debuglogfile.filedir" value="[the directory]"/>`.

### Issues with HTTP Batch after Upgrading

When upgrading from MediationZone 8 to MediationZone 9, there are the following issues with the HTTP Batch agent:

*   In MediationZone 8, the HTTP Batch agent has a non-standard way to configure keystore information where instead of referencing a file on disk, the full file content is kept in the configuration. Currently there is no way to configure this in the same way in MediationZone 9.
    
*   If you configure a keystore in MediationZone 8, either in the profile or in the agent, the certificate handling will be completely disabled, and all server certificates are accepted. This is different compared to the REST client agent where the profile/keystore is used as both keystore and truststore.
    

### Configuration History Loss After Upgrade from MediationZone 8

After upgrading from MediationZone 8, existing configuration history will no longer be available. This issue has been fixed in version 9.4.1.0.

### Deleted Configuration History Unavailable After Upgrade from MediationZone 8

After upgrading from MediationZone 8, previously deleted configuration history in MediationZone 8 is no longer accessible in the Configuration Tracer. This issue has been fixed in version 9.4.1.0.

### Only the first EC is started when multiple ECs are specified

When specifying multiple ECs during installation using a comma-delimited format (e.g., ec1,ec2,ec3), the installation completes successfully. However, only the first EC (ec1) is started post-installation. The remaining ECs are not started as expected.

### Workflow unable to be opened after upgrade

You may be unable to open the workflow after upgrading from MediationZone 9.2.2.x or MediationZone 9.2.3.x to MediationZone 9.4.0.0 or above.

This issue only happens to MediationZone 9.2.2.x or MediationZone 9.2.3.x with workflows containing the HTTP2 Client agent.

### Data Veracity Profile Invalid after Upgrading from MZ8.X

After you upgrade from MediationZone 8.x to MediationZone 9.x, Data Veracity profiles become invalid. To fix this issue, you must revalidate and save the Data Veracity profile in Web Desktop.

User Interface issues
=====================

New Desktop Issues
------------------

### Database Agent Assignment Tab Value Are Not Cleared

When Value Type is set to "To UDR" or "NULL", the Value column are not cleared.

### Database Agent MIM Browser Need To Click Twice To Close It

The MIM browser open from database agent, need to close it by hitting twice on cancel button or the X button to close it.

### External Reference Profile Datalist Can Be Altered in Read-Only Mode

When certain procedures are made, it is possible to alter the data list found in the external reference profile while the read-only mode is used. This causes a system-wide DRRCPException to be thrown.

### Type Assigned Indication not Shown in MIM Browser

This can be viewed in the Legacy Desktop if required.

### Idle Timeout Only Warns the User Once

Inactive users will be logged out after a configurable period, following a warning to that effect. If a user is active after the warning they won't be logged out, but if they are inactive again then they will be logged out with no warning. 

### Data Veracity Repair Jobs Show in One Line

When viewing the repair jobs in the new UI they are displayed in one line which is hard to read.

### Config Locked by Same User

Under some circumstances, a configuration may be locked by the same user on the web desktop. The workaround could be open the legacy desktop to unlock it.

Accessibility Issues
--------------------

The new web-native desktop aims to be fully accessible, but there are currently some outstanding issues regarding this. These include:

*   In some interfaces, the keyboard navigation doesn't follow the ideal order or convention
    
*   Incorrect behavior of radio buttons
    

Workflow Configuration Editor Issues
------------------------------------

### Workflow Editor in Legacy Desktop prompts to save changes for Web Desktop workflows on close

In the Legacy Desktop, when closing a workflow configuration originally saved in the Web Desktop, the user may be prompted to save changes, even if no changes were made. This occurs because the Legacy and Web Desktops use different mechanisms to draw routes. Selecting “No” in the prompt will close the workflow without saving any changes.

Known Differences Between Desktops
----------------------------------

There are some known, minor issues with differences between the two Desktops.

Data Veracity issues
====================

Data Veracity Search Filtering For Some Fields Are Case-Sensitive
-----------------------------------------------------------------

The filtering for the `source_node` and `message` fields in the Data Veracity Search & Repair table are case-sensitive.

Data Veracity Filter's Full Query Is Not Available on Desktop
-------------------------------------------------------------

The full filter query for Data Veracity is not available for viewing on the Desktop. A partial display of the query can be seen in the filter listing under Data Veracity > Filter listing.

Adding an Empty Query Group With A Parent Condition In Data Veracity Search & Repair Filter Will Result In An Error
-------------------------------------------------------------------------------------------------------------------

Attempting to add an empty query group with a parent condition will cause an error to be thrown upon clicking **OK**. A sample of the query setup is shown below.

Importing Old Data Veracity Collection Agent Workflow Configurations Returned Validation Errors  
  

-----------------------------------------------------------------------------------------------------

If you have an old Data Veracity Collection Agent Workflow configuration from version 8.x, it is possible that validation errors about invalid Analysis Agents may occur.

**Example error during import:**

`The following agents returned validation errors. Analysis_1 is invalid.`

`The UDR type DataVeracityUDR (DataVeracity) doesn't exist`

**Example error when viewing the invalid workflow Analysis Agent configuration:**

`Error: Failed to set UDR Types`

`Message: Unable to create UDR type description from DataVeracityUDR (DataVeracity).`

To resolve this, you will need to re-add the Data Veracity UDR for Analysis Agent input UDR Types or use the **Set To Input** button if applicable. After adding the appropriate Analysis UDR Types, save the workflow configuration.

Data Veracity Filters Are Not Refreshed Automatically
-----------------------------------------------------

The Filter page is not always the latest, after creating a new Filter from the Data Veracity Search page, you may need to click the **Refresh** button to view it.

Data Veracity New Restricted Fields That Were Used For An Existing Repair Rule Is Not Disabled
----------------------------------------------------------------------------------------------

If setting a new restricted field that was used in a previously created Repair Rule, it is expected that the rule on the said field should be grayed out when viewing the saved Repair Rule and be ignored when applying repair tasks.

This is not the case as the rule on the said field still appears to be editable in the old Saved Repair Rule.

Duplicate UDR issues
====================

Duplicate UDR Inspector Stuck Loading When Attempting To Delete Records
-----------------------------------------------------------------------

When a Duplicate UDR profile is being used by a running workflow, attempting to delete any records for that profile in Duplicate UDR Inspector would cause the Inspector to be stuck loading.

System Log Shows Unknown User On Deleting A Record In Duplicate UDR Inspector
-----------------------------------------------------------------------------

After deleting any records in Duplicate UDR Inspector, the log message in the System Log, will show the Username as <Unknown>.

Duplicate UDR Inspector Allows To Delete Records Without Profile Locking
------------------------------------------------------------------------

Currently, when executing a workflow using the Duplicate UDR profile, the profile remains unlocked, allowing for the deletion of records from the Duplicate UDR Inspector.

Duplicate UDR Inspector Didn’t Return Records Properly
------------------------------------------------------

With certain search date criteria in Duplicate UDR Inspector, some records are not returned.

Duplicate UDR MIMs Shows 0
--------------------------

Duplicate UDR Inspector shows these MIMs as 0 even when there are Duplicate UDR caught.

Dup\_UDR\_1.dups UDRs

Dup\_UDR\_1.Inbound UDRs

Dup\_UDR\_1.Outbound UDRs

Dup\_UDR\_1.r\_3 UDRs

Incorrect Handling When Duplicate UDR Process Old Data With System Arrival Time
-------------------------------------------------------------------------------

With the SQL Storage Duplicate UDR profile set to use `System Arrival Time`, UDRs with dates older than the system time on the Platform will not be handled properly. The Duplicate UDR Inspector will not display any data despite the UDRs being processed.

When using File Storage Duplicate UDR profile with `System Arrival Time` as well, you might see Records and Duplicates as 0 in the legacy desktop Duplicate UDR Inspector.

Duplicate UDR Inspector Table Header Row Count Is Not Updated When Records Found Is 0
-------------------------------------------------------------------------------------

When searching a profile that has no records after previously searching with a profile that has any records, the table header would still display previous row count.

Rename Duplicate UDR Profile Doesn’t Auto Reflect In Duplicate UDR Agent
------------------------------------------------------------------------

When renaming a Duplicate UDR profile in the configuration browser, the Duplicate UDR agent that is using this profile is does not refresh with the new name automatically. This does not affect the workflow when executing with the profile.

Exception Thrown When Truncating Previous Tables After Changing DB Profile In Duplicate UDR Profile
---------------------------------------------------------------------------------------------------

Upon saving a copy of Duplicate UDR profile A to another Duplicate UDR profile. Changing the DB profile to a different schema and clicking on Yes at the confirmation message to truncate previous tables would lead to an exception error.

File Directory Is Not Empty When Delete Duplicate UDR File Storage Profile
--------------------------------------------------------------------------

When deleting a Duplicate UDR File Storage profile and choosing Yes to delete relational data, the system will fail to empty the File Directory.

ECS
===

Error Viewing UDR for Ultra In Workflow Packages
------------------------------------------------

The UDR cannot be viewed in ECS Inspector if the Ultra exists only within workflow packages.

Reference Data Management
=========================

Reference Data Management Table Shows No Data And All Functions Are Locked
--------------------------------------------------------------------------

After searching in Reference Data Management with any number of results on the table, navigate away from Reference Data Management to another page.

Navigate back to Reference Data Management and click on Get Started.

Once the Query dialog is opened, refresh the page, and click on Query to select the same profile and table and the apply, you would find that table is now empty, and all functions are locked.

Import/Export Ongoing Process Are Not Aborted When Navigating Away From Reference Data Management
-------------------------------------------------------------------------------------------------

Running import/export processes are not aborted when navigating away from the Reference Data Management page.

SAPCC Rest Agent
================

Unable To Add Additional Parameter In Desktop Online Workflow Page
------------------------------------------------------------------

In Desktop Online Add/Edit Workflow page, click on the Add button for Additional Parameters field, we will see the pop up missing Key and Value fields, so currently user is unable to add Additional Parameters in Workflow page. However, user can add Additional Parameters in Legacy Desktop.

Other issues
============

Error Thrown When SAPCC Agent Not Added With Any Host
-----------------------------------------------------

In the SAP CC Batch agent, do not add any host, click the **Save As** button, and you will find the error shown below: 

java.lang.NullPointerException: Cannot invoke "String.matches(String)" because "hosts" is null

Inappropriate Validation Handling On Workflow Group Scheduling
--------------------------------------------------------------

In Workflow Group Scheduling, when adding a duplicate execution day plan, it prompts the wrong validation message content and if the user continues to save, scheduling data will be wiped off.

Database Forwarding Agent Validation Message
--------------------------------------------

In Database Forwarding Agent, when we have a field NULL/To UDR, the validation message that prompted does not properly describe the problem.

External References Can Be Removed when a Workflow is Dependent on It
---------------------------------------------------------------------

External references of the type Database Properties can be removed even if they are in use. Any workflows using these references will become invalid.

Keystore Information Is Gone After Imported Notification Workflow From MZ8.3
----------------------------------------------------------------------------

System Import Notification Workflow from MZ8.3, found that Keystore information in the SAP CC Notification agent is gone.

SAP RFC Workflow Hangs when Setting Date Data Type
--------------------------------------------------

Users may encounter suspended workflows when setting SAP RFC functions with the Date data type using the SAP Java Connector (JCo) library release 3.1.4. This issue happens specifically with the handling of date fields. It is recommended to upgrade to SAP Java Connector (JCo) library release 3.1.11 or later to avoid this issue. The newer releases contain fixes that prevent the workflow from hanging when handling Date data types.

Realtime Workflows Hangs when Stopping
--------------------------------------

You may encounter suspended workflows when attempting to stop Real-Time workflows containing the agents below. Only by restarting the Execution Context (EC) will the workflows resume functionality.

Workflows containing the following agents might be affected:

*   TCP Collection
    
*   Diameter Stack
    
*   GCP PubSub Subscriber
    
*   IPDR
    
*   MQTT
    
*   Netflow
    
*   Radius Server
    
*   Radius Client
    
*   SAP RFC Processor
    
*   SAPCC Batch
    
*   SAPCC Notification
    
*   SAPCC Online
    
*   Workflow Bridge Collector
    

This issue was introduced in MediationZone 9.4.0.0 and was fixed in MediationZone 9.4.1.0.

Imported workflow throws NullPointerException at first run after System Import
------------------------------------------------------------------------------

You may encounter a NullPointerException when running a workflow imported from MediationZone 9.2.2.x or MediationZone 9.2.3.x, that contains the HTTP2 Client agent.

The workaround for this issue is to re-save the workflow after importing the configuration.

Missing OpenAPI Specification Information in Operations REST Interface
----------------------------------------------------------------------

The OpenAPI specification files generated in the Swagger documentation for the Operations REST Interface contain some missing information. This is due to some issues with the library used to generate the Swagger documentation. For example, areas affected include description of parameters and list of enums, and affects the following endpoints:

*   `http(s)://<platform server>:<platform port>/ops/mz/wf/v1/api-docs` – Workflows API
    
*   `http(s)://<platform server>:<platform port>/ops/mz/wfg/v1/api-docs`– Workflow Groups API
    
*   `http(s)://<platform server>:<platform port>/ops/extref/v1/api-docs` – External References API
    
*   `http(s)://<platform server>:<platform port>/ops/mz/host/v1/api-docs` - Host API
    
*   `http(s)://<platform server>:<platform port>/ops/mz/pico/v1/api-docs` - Pico API
    

A complete YAML file with all the information is attached to documentation page for your reference, you must not download the generated YAML file available on the Swagger documentation endpoints.

Providing the complete YAML file is a temporary workaround, we will revert to using the Swagger documentation endpoints once the generation issue is resolved.

Missing Security Profile From HTTP/2 Client After Importing From MediationZone 8.3
----------------------------------------------------------------------------------

You will encounter an issue where the Security Profile configured in the HTTP/2 Client in MediationZone 8.3 will be missing when the workflow with the HTTP/2 agent is imported into this version.

You will have to manually add the Security Profile back into the HTTP/2 Client after the import.

This issue will be fixed in MediationZone 9.4.2.0.