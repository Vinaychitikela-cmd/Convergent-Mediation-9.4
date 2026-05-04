The SNC (Secure Network Communcations) is available and enabled by default in the SAP RFC agent to provide additional security layer to the connection. This page contains the additional information and steps to setting up the SNC for SAP RFC Profile.

Environment Preparation
=======================

On all servers, update the .bashrc with the following env variables. The SNC directory is assumed to be /sapmntmz/snc.

wide1800

Configuration
=============

Follow the steps below to set up the required SNC.

note

**Note!**

You are required to replace the <values> in the following commands with your local values.

**Note!**

You are required to replace the <values> in the following commands with your local values.

1.  Prior to setting up the SNC, ensure that the SAP tooling is installed in the /sapmntmz/snc directory.
    
2.  On the CM server, generate a client PSE with the following:
    
    ,OU=,C="\]\]>
3.  Create the credentials and attach them to the OS users.
    
4.  Export the certificate.
    
5.  Import the certificate to the SAP RFC server. This certificate does not require a signature.
    
6.  The SAP RFC Server provides a signed certificate to be placed in local PSE on the CM server.
    
7.  Next, restart the platform.
    

SNC Validation
--------------

Once you have completed the configuration, you can now validate the SNC by creating an RFC Profile with the SNC option selected. For more information, refer to SAP RFC Profile.