This page outlines known issues that have been fixed in releases after 9.4.0.0.

**Found in Version**

**Fixed in Version**

**Case ID**

**Internal ID**

**Summary**

Pre-release

9.4.1.0

XE-17915

[Configuration History Loss After Upgrade from MediationZone 8](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1020658478/Fixed+Known+Issues+9.4.1.12#xe17915)

Pre-release

9.4.1.0

XE-18568

[Deleted Configuration History Unavailable After Upgrade from MediationZone 8](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1020658478/Fixed+Known+Issues+9.4.1.12#xe18568)

Pre-release

9.4.1.0

XE-18149

[Only the first EC is started when multiple ECs are specified](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1020658478/Fixed+Known+Issues+9.4.1.12#xe18149)

Pre-release

9.4.1.0

XE-12410

[Keystore Information Is Gone After Imported Notification Workflow From MZ8.3](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1020658478/Fixed+Known+Issues+9.4.1.12#xe12410)

Pre-release

9.4.1.0

XE-10172  
XE-11203

[Error Occurs When Performing Multiple Installations on a Host with Different UNIX User IDs](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1020658478/Fixed+Known+Issues+9.4.1.12#xe10172)

Pre-release

9.4.1.1

XE-8343

[Data Veracity Filters Are Not Refreshed Automatically](https://infozone.atlassian.net/wiki/spaces/MD94/pages/1020658478/Fixed+Known+Issues+9.4.1.12#%5BinlineExtension%5DData-Veracity-Filters-Are-Not-Refreshed-Automatically)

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