This section provides information on how to configure a keystore with a Trusted Certificate and private key.

The following instructions assume the following:

*   A private key for the certificate in PEM (Privacy Enhanced Mail) format. In the example this private key is named `private-key.pem`.
    
*   An X.509 trusted certificate configured with an FQDN (Fully Qualified Domain Name). In the example this trusted certificate is named `server.crt`.
    
*   A file containing the CA certificate chain. Both root and intermediate certificates must be present. In the example this file is named `ca.crt`.
    

To convert the X.509 certificate and private key to pkcs12 format:

wide1800 Verifying - Enter Export Password: \]\]>note32351f3e-ae80-40eb-bdb4-1dff995f1c1c

**Note!**

The default keystore alias for the certificate is `platform` but can be reconfigured, see HTTP Configuration Properties. If this has been done, change the alias in the command provided above.

**Note!**

The default keystore alias for the certificate is `platform` but can be reconfigured, see [HTTP Configuration Properties](/wiki/spaces/MD93/pages/204613202/HTTP+Configuration+Properties). If this has been done, change the alias in the command provided above.

You can now use the keystore file, server.p12.