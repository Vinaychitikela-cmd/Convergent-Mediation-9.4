You open the **SAP CC Notification** agent configuration dialog from a workflow configuration. To open the SAP CC Online agent configuration, click  **Configuration → New Configuration**. Select  **Workflow** from the Configurations dialog. When prompted to  **Select workflow type**, select **Realtime**. Click **Add agent** and select **SAP CC Notification** from the Agent Selection dialog.

_SAP CC Notification agent configuration dialog_

Setting

Description

Hosts

In this section, add the IP address/hostname and external charging port of at least one SAP Convergent Charging Core server Dispatcher Instance. You can add additional hosts and reorder the hosts list using the **Add, Edit, Remove, Up,** and **Down** buttons. 

_**Connection Settings**_

Enable API Authentication

When enabled, this option will ensure that API Authentication will be used. Enter the associated credentials in the fields to configure this option. 

note

### Note!

API Authentication is only available for SAP CC version 4.1 SP2 and later.

### Note!

API Authentication is only available for SAP CC version 4.1 SP2 and later.

User Name

Enter the username for API authentication. 

Password

Enter the password for API authentication. 

Timeout

Enter the notification timeout value in ms.

Enable Secured Connection

Select this to use TLS encrypted communication with **Hosts**.

For more information about setting up Secured Connection, refer to SAP CC Secured Connection.

Keystore Path

Enter the path to the keystore on an Execution Container host. The path must be the same for all hosts.

note

### Note!

The keystore format to be used by this particular agent is PKCS12 only.

### Note!

The keystore format to be used by this particular agent is PKCS12 only.

Keystore Password

Enter the password of the keystore.

_**Debugging**_

Enable Debug Events

When enabled, this option will turn on debug events.