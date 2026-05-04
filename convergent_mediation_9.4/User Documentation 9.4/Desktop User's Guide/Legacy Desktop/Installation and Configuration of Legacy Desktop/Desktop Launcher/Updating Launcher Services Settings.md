INLINE

To update the settings of a launcher service, click the cogwheel icon ( ) next to the name or right-click and then select **Service Settings** from the pop-up menu.

Configuration Tab
=================

To update the name or URL of a launcher service, select the **Properties** tab.

_Service Settings - Configuration tab_

Security Tab
============

The **Security** tab contains settings related to digital certificates that are required for a secure connection, via HTTPS, and the cryptographic key that is required when client authentication is enabled on the Platform.

_Service Settings - Security tab_

The first time that you establish a secure connection to a Platform, the **Trusted Certificates field will be populated** automatically**.** If the certificate from the Platform changes, you will be prompted to accept the new certificate.

When client authentication is enabled, you must import a key in the **Client Key** field. You can import the key from a keystore file or you may copy the key from an existing instance in the Desktop Launcher.

Importing Key from File
-----------------------

1.  Right-click on the **Client Key** field and select **Import Key from File**.   
    
2.  Select the keystore file and then click **OK**.   
    
3.  Enter the password at the prompt. 
    

Copy Key from Existing Instance or Launcher Service
---------------------------------------------------

1.  Right-click on the **Client Key** field and select **Copy Key From Instance** or **Copy from Service.**   
      
    
2.  Select a name of an instance or launcher service from the sub-menu.
    

For further information about security settings and how to enable client authentication, see Network Security.