The following provides important information related to MediationZone 9.4:

Upgrade Directly from MediationZone 8.3
=======================================

We usually require step-wise upgrades between all majors and minors, but with this release, you can upgrade directly from 8.3, see Upgrading from MediationZone 8.3.

This is a deviation from the regular procedure for this release.

Standalone Execution Context replaced with Standalone Workflows
===============================================================

The PICO type ECSA (Execution Context - Standalone) has been replaced with a generic EC (Execution Context) in MediationZone 9.0. Standalone execution is instead controlled on a workflow level (workflow can execute either in "Normal" mode, or "Standalone" mode) and the generic EC can run both Normal and Standalone workflows.

ECSAs are upgraded to ECs, and the process to control workflow execution mode is described here: Execution Tab

Support for Insecure Ciphers Removed
====================================

Support for using the old RC4 or ARCFOUR ciphers in the SFTP agents have been removed since these ciphers are considered insecure.

Deprecated Agents or Features
=============================

When the term _deprecated_ is used for an agent or a feature, this means:

*   The agent or feature is still available for use in the current version.
    
*   You are **not** encouraged to use the agent or feature long-term.
    
*   You need to switch to an alternative soon as the agent and feature will be replaced, or sunset in upcoming versions.
    

note7e787a20-878e-4aee-b17a-fd85617905ea

**Note!**

Profiles and agents to be deprecated:

*   REST Server profile
    
*   REST Client agent
    
*   REST Server agent
    
*   HTTPD agent
    
*   Desktop Launcher
    
*   Legacy Kafka agents
    
*   Real-Time Disk collection agent
    
*   Real-Time Diskforwarding agent
    
*   Legacy Ultra Avro
    

**Note!**

Profiles and agents to be deprecated:

*   REST Server profile
    
*   REST Client agent
    
*   REST Server agent
    
*   HTTPD agent
    
*   Desktop Launcher
    
*   Legacy Kafka agents
    
*   Real-Time Disk collection agent
    
*   Real-Time Diskforwarding agent
    
*   Legacy Ultra Avro
    

Replaced and Sunset Functionality
=================================

Functionality that has been replaced with a functional equivalent or sunset from the product is described in the MediationZone 9 Product Catalog here: 12\. APPENDIX - Changes from 8.3 Product Catalog

Some Functionality only Available in Legacy Desktop Client
==========================================================

Certain features have not yet made it into the new Desktop and are only available in the Legacy Desktop client. These are described in Legacy Desktop.

Auto Edit Mode in UDR File Editor
=================================

While editing UDRs in bulk, there is a mode available called **Auto Edit**. Using this mode you can edit multiple UDRs using matchers and assignments. See Editing a Bulk of UDRs. This mode is available in Legacy Desktop only.

REST is not Supported for Conditional Trace
===========================================

In this new version of Conditional Trace, REST is not supported, configurations can be done in Desktop only.

Context-Sensitive Help and Offline Documentation in Browser Not Available
=========================================================================

For this release, documentation is available in InfoZone and PDF format only.

Performance Degradation When Using Unsupported Oracle versions and Oracle JDBC drivers
======================================================================================

As a result of our performance testing for MediationZone 9.3 and using Oracle database, there is noticeable performance degradation when connecting to Oracle versions older than Oracle 19 and using Oracle JDBC drivers older than OJDBC 10. We recommend that you use the latest supported Oracle versions and Oracle JDBC drivers when using MediationZone 9.3.

Importing Old IPDR SP Agent Workflow Configurations Returned Validation Errors
==============================================================================

If you have an old IPDR Workflow configuration from version 8. x, it is possible that validation errors about invalid IPDR SP agents may occur.

Example error during import:

wide1800

To resolve this, you will need to open the workflow and save the workflow configuration.

Alternatively, you can manually add “#” to each “Default value is …” in the IPDR SP agent’s Advanced Properties tab.

Unavailable mzsh Commands
=========================

In this release the following mzsh commands from 8.x are not available:

**Command**

**Comment**

*   db-scripts
    

*   jcreate
    

*   keytool
    

*   kpimodel
    

Not needed anymore since the structure of the model can now be viewed in the user interface.

*   apl-loglevel
    

*   pexport
    

*   reloadkeystore
    

*   spaceactivation
    
*   spacecopy
    
*   spacecreate
    
*   spacelist
    
*   spaceremove
    

Not valid any more since Configuration Spaces is no longer available.

*   spark
    

*   udrview
    

*   echo
    

Proxy Support
=============

Proxy support has not been added for any additional agents or functions in this release.

**Hint**!

Proxy support has previously been added for:

*   GCP Storage agent
    
*   HTTP APL functions
    
*   HTTP Batch agent
    
*   HTTP2 APL Functions
    
*   GCP agents
    
*   HTTP/2 Client agent
    
*   Salesforce Streaming agent
    
*   Web Service agents
    
*   Amazon S3
    
*   HTTP/2 Server agent
    
*   REST Client\_Deprecated Agent
    

SAP CC agents only support SAP CC version 2023
==============================================

SAP CC server version 2023 [requires client applications to run on Java 17](https://me.sap.com/notes/3307585)[.](https://me.sap.com/notes/3307585%5D.) Since MediationZone 9.x is based on Java 17 , SAP CC agents only support SAP CC server version 2023. When upgrading from MediationZone 8.3.x to MediationZone 9.x, it is essential to ensure simultaneous upgrade to both Java 17 and SAP CC version 2023 as well.

For SAP CC server version 2022 or earlier, please use Java 8-based clients, such as on MediationZone 8.3.x.

HTTP/2 Client Agent with Retry Interval for Full Queues (ms)
============================================================

In MediationZone 8.3.x, the minimum value for **Retry Interval for Full Queues (ms)** in the HTTP/2 Client agent was 0. In MediationZone 9.4, this minimum value has been increased to 1. After upgrading, any workflows containing HTTP/2 Client agent configured with a value of 0 will be invalid. To resolve this issue, reconfigure the value to at least 1.

Workflow Bridge Batch Forwarder Agent sends DrainCycleUDR in a more strict way
==============================================================================

After fixing bug XE-22355 the Workflow Bridge Forwarder Agents behaviour has been to corrected to wait with sending a DrainCycleUDR until replies to all sent ConsumeCycleUDRs have been received.  
This behaviour can be disabled (meaning a DrainCycleUDR is sent without waiting for all the replies) using a system property set on execution context level called `wfb.replies.relaxed`. See Execution Context Properties for more information.