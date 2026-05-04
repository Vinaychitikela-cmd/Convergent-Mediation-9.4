You open the SAP CC Processing agent configuration dialog from a workflow configuration. To open the SAP CC Batch agent configuration, click  **Configuration → New Configuration**. Select  **Workflow** from the Configurations dialog. When prompted to  **Select workflow type**, select **Batch**. Click **Add agent** and select **SAP CC Batch** from the **Processing** tab of the Agent Selection dialog.

notea5a732b42377

### Batch Workflow only.

Using the SAP CC Batch agent in a Batch workflow will allow the agent to send a call synchronously to the SAP server.

### Batch Workflow only.

Using the SAP CC Batch agent in a Batch workflow will allow the agent to send a call synchronously to the SAP server.

_SAP CC Batch agent batch workflow configuration - Connection tab_

Setting

Description

Hosts

In this section, add the IP address/hostname and external charging port of at least one SAP Convergent Charging Core server Dispatcher Instance.

Enable Transaction Safe

Select this check box to enable transaction safety. This is a batch workflow feature.

### SAP CC Batch agent Batch workflow functionality.

SAP CC does not support rollback on operations that has already been executed. In order to achieve transaction safety,  the agent will utilize a database to keep track of which record that has been processed. In a scenario where the workflow aborts, the agent will be able to refer to the database to determine which records were processed before the abort and prevent duplicated records from being processed.

Database

The database profile to commit the records to. Prior to running this workflow, a table needs to be created in the respective database. For example SQL scripts to create tables for the database, refer to Prepare Database for Transaction Safe Setup.

note61a44ef3d527

### Supported Databases

We support Oracle 9 onward, PostgreSQL 9 onward and SAP Hana version 2.0 SPS 05 onward.

### Supported Databases

We support Oracle 9 onward, PostgreSQL 9 onward and SAP Hana version 2.0 SPS 05 onward.

DB Commit Size

The size of the commit to be performed to the database.

Enable Authentication

Select this check box to enable charging API authentication.

notebf012d0e0532

### Note!

Charging API Authentication is only available for SAP CC version 4.1 SP2 and later.

### Note!

Charging API Authentication is only available for SAP CC version 4.1 SP2 and later.

User Name

SAP CC user id

Password

The password for the SAP CC user

Timeout

The timeout (in milliseconds) to apply for each connection

Enable Secured Connection

Select to use TLS encrypted communication with **Hosts**.

For more information about setting up Secured Connection, refer to SAP CC Secured Connection .

Keystore Path

The path to the keystore on an Execution Container host. The path must be the same for all hosts.

### Note!

The keystore format to be used by this particular agent is PKCS12 only.

Keystore Password

The password for the keystore

Advanced Settings Tab
---------------------

The **Advanced Settings** tab contains extended configuration options for the agent.

_SAP CC Batch agent batch workflow configuration - Advanced Settings Tab_

Setting

Description

Enable Debug Events

Select this check box to enable debug mode. This option is useful for testing purposes.

Convert BigDecimal Response to String

Select this check box to allow conversion of the BigDecimal data type from the SAP Convergent Charging response into string. By default, the check box is empty.

### Note!

In terms of backwards compatibility, enabling this option prevents any compatibility issues with workflows that support the configurations from before the BigDecimal data type was introduced in version 8.0.5.0.

Database-PreparationPrepare Database for Transaction Safe Setup
---------------------------------------------------------------

### Oracle

To create the table in Oracle, follow the command below:

sqlwide1800

### PostgreSQL

To create the table in PostgreSQL, follow the command below:

sqlwide1800

### SAP Hana

**SAP Hana Schema**

You need to create a schema if your default schema is SYSTEM (which seems to be the case for SAP Hana). The MZ\_SAP\_CC\_BATCH\_STATE table must not be within schema SYSTEM or SYS.

To create the table in SAP Hana, follow the command below:

sqlwide1800