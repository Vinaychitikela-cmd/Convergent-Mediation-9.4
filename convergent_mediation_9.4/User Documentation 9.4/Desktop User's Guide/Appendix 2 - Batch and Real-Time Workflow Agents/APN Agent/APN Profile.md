To use Apple Push Notification functionality, you need an Apple Entitlement certificate specified in the APN profile. This profile is loaded when you start a workflow that relies on it. Any changes to the profile will take effect once you restart the workflow.

Configuration
=============

In the APN profile configuration, enter the details required to register the Apple Push Certificate.

_APN profile configuration_

**Setting**

**Description**

File Path

Enter the path and file name of the Apple Push certificate in this field.

Password

Enter the password for the certificate in this field.

Bundle Id

Enter the bundle id for the certificate in this field.

Production

Select this check box if the certificate is a production certificate. Otherwise, it will be considered a development certificate.