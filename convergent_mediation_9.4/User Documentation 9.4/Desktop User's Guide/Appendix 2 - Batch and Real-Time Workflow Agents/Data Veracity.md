Data Veracity is used when UDRs fail validation and manual intervention is needed before they can be successfully processed. Erroneous UDRs are sent to their respective database tables that are formatted to the structure of the UDRs, the sending of the data requires the Data Veracity Forwarding agent to be used in a batch workflow. To collect data from the respective database tables, the Data Veracity Collection agent is used in a batch workflow. Batches are sent to the Data Veracity database when configured in the [https://infozone.atlassian.net/wiki/x/\_DH9F](https://infozone.atlassian.net/wiki/x/_DH9F) in Workflow Properties.

Using the Data Veracity Web UI Editor, UDRs may be examined, marked for deletion, force deleted or updated.

Data Veracity currently supports the following databases:

*   Oracle Database 19c
    
*   PostgreSQL 13 
    
*   PostgreSQL 14
    
*   PostgreSQL 15
    
*   SAP HANA 2.0 SP 7
    

Prerequisites
=============

The reader of this information should be familiar with:

*   The MediationZone Platform
    
*   Database Administrations
    

falsetruefalsetruetruetruetruefalse

The section has the following subsections: