This page outlines known issues that have been fixed in releases after 9.4.0.0.

**Found in Version**

**Fixed in Version**

**Case ID**

**Internal ID**

**Summary**

Pre-release

9.4.1.0

XE-17915

[Configuration History Loss After Upgrade from MediationZone 8](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#xe17915)

Pre-release

9.4.1.0

XE-18568

[Deleted Configuration History Unavailable After Upgrade from MediationZone 8](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#xe18568)

Pre-release

9.4.1.0

XE-18149

[Only the first EC is started when multiple ECs are specified](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#xe18149)

Pre-release

9.4.1.0

XE-12410

[Keystore Information Is Gone After Imported Notification Workflow From MZ8.3](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#xe12410)

Pre-release

9.4.1.0

XE-10172  
XE-11203

[Error Occurs When Performing Multiple Installations on a Host with Different UNIX User IDs](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#xe10172)

Pre-release

9.4.1.1

XE-8343

[Data Veracity Filters Are Not Refreshed Automatically](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#%5BinlineExtension%5DData-Veracity-Filters-Are-Not-Refreshed-Automatically)

Pre-release

9.4.2.0

XE-14413

[Unable To Add Additional Parameter In Desktop Online Workflow Page](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#Unable-To-Add-Additional-Parameter-In-Desktop-Online-Workflow-Page)

Pre-release

9.4.2.0

XE-21189

[Workflow unable to be opened after upgrade](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#Workflow-unable-to-be-opened-after-upgrade)

Pre-release

9.4.2.0

XE-21189

[Imported workflow throws NullPointerException at first run after System Import](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#Imported-workflow-throws-NullPointerException-at-first-run-after-System-Import)

Pre-release

9.4.2.0

XE-11783

[Reference Data Management Table Shows No Data And All Functions Are Locked](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#Reference-Data-Management-Table-Shows-No-Data-And-All-Functions-Are-Locked)

Pre-release

9.4.2.0

XE-20506

[Missing Security Profile From HTTP/2 Client After Importing From MediationZone 8.3](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#Missing-Security-Profile-From-HTTP%2F2-Client-After-Importing-From-MediationZone-8.3)

9.2.0.0

9.4.2.0

XE-12775

[System Log Shows Unknown User On Deleting A Record In Duplicate UDR Inspector](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#System-Log-Shows-Unknown-User-On-Deleting-A-Record-In-Duplicate-UDR-Inspector)

9.2.0.0

9.4.2.0

XE-12783

[Duplicate UDR Inspector Table Header Row Count Is Not Updated When Records Found Is 0](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#Duplicate-UDR-Inspector-Table-Header-Row-Count-Is-Not-Updated-When-Records-Found-Is-0)

9.4.0.0

9.4.2.0

XE-22361

[Error Viewing UDR for Ultra In Workflow Packages](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1125581319/Fixed+Known+Issues+9.4.2.1#Error-Viewing-UDR-for-Ultra-In-Workflow-Packages)

xe17915Configuration History Loss After Upgrade from MediationZone 8
====================================================================

After upgrading from MediationZone 8, existing configuration history will no longer be available. This issue will be fixed in future releases.

xe18568Deleted Configuration History Unavailable After Upgrade from MediationZone 8
===================================================================================

After upgrading from MediationZone 8, previously deleted configuration history in MediationZone 8 is no longer accessible in the Configuration Tracer. This issue will be fixed in future releases.

xe18149Only the first EC is started when multiple ECs are specified
===================================================================

When specifying multiple ECs during installation using a comma-delimited format (e.g., ec1,ec2,ec3), the installation completes successfully. However, only the first EC (ec1) is started post-installation. The remaining ECs are not started as expected.

xe12410Keystore Information Is Gone After Imported Notification Workflow From MZ8.3
===================================================================================

System Import Notification Workflow from MZ8.3, found that Keystore information in the SAP CC Notification agent is gone.

xe10172Error Occurs When Performing Multiple Installations on a Host with Different UNIX User IDs
=================================================================================================

The `/tmp/syslog/syslog-debug.log` file is created when a host machine contains an MZ 9 installation. This file will be overwritten by any subsequent MZ 9 installations that are performed on the same host machine with a different UNIX user ID. However, the attempt to overwrite this file will fail and cause errors to the subsequent installations.

To solve this issue, modify the `platform.xml` file setting by using the `mzsh topo open platform` command. Edit the `platform.xml` file, and change the directory to use another directory using the following command: `<property name="mz.syslog.debuglogfile.filedir" value="[the directory]"/>`.

xe8343Data Veracity Filters Are Not Refreshed Automatically
===========================================================

The Filter page does not always show the latest filters. After you create a new filter from the Data Veracity Search page, click the **Refresh** button to view it. 

Unable To Add Additional Parameter In Desktop Online Workflow Page
==================================================================

In Desktop Online Add/Edit Workflow page, click on the Add button for Additional Parameters field, we will see the pop up missing Key and Value fields, so currently user is unable to add Additional Parameters in Workflow page. However, user can add Additional Parameters in Legacy Desktop.

Workflow unable to be opened after upgrade
==========================================

You may be unable to open the workflow after upgrading from MediationZone 9.2.2.x or MediationZone 9.2.3.x to MediationZone 9.4.0.0 or above.

This issue only happens to MediationZone 9.2.2.x or MediationZone 9.2.3.x with workflows containing the HTTP2 Client agent.

Imported workflow throws NullPointerException at first run after System Import
==============================================================================

You may encounter a NullPointerException when running a workflow imported from MediationZone 9.2.2.x or MediationZone 9.2.3.x, that contains the HTTP2 Client agent.

The workaround for this issue is to re-save the workflow after importing the configuration.

Reference Data Management Table Shows No Data And All Functions Are Locked
==========================================================================

After searching in Reference Data Management with any number of results on the table, navigate away from Reference Data Management to another page.

Navigate back to Reference Data Management and click on Get Started.

Once the Query dialog is opened, refresh the page, and click on Query to select the same profile and table and the apply, you would find that table is now empty, and all functions are locked.

Missing Security Profile From HTTP/2 Client After Importing From MediationZone 8.3
----------------------------------------------------------------------------------

You will encounter an issue where the Security Profile configured in the HTTP/2 Client in MediationZone 8.3 will be missing when the workflow with the HTTP/2 agent is imported into this version.

You will have to manually add the Security Profile back into the HTTP/2 Client after the import.

System Log Shows Unknown User On Deleting A Record In Duplicate UDR Inspector
-----------------------------------------------------------------------------

After deleting any records in Duplicate UDR Inspector, the log message in the System Log, will show the Username as <Unknown>.

Duplicate UDR Inspector Table Header Row Count Is Not Updated When Records Found Is 0
-------------------------------------------------------------------------------------

When searching a profile that has no records after previously searching with a profile that has any records, the table header would still display previous row count.

Error Viewing UDR for Ultra In Workflow Packages
------------------------------------------------

The UDR cannot be viewed in ECS Inspector if the Ultra exists only within workflow packages.