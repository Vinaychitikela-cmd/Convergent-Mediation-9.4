To enable one-way SSL On HTTP, follow the steps in this page.

You need to prepare a keystore with a certificate and private key before enabling one-way SSL on HTTP.

Refer to Configuring a Keystore to create your own Keystore with a trusted certificate and private key.

You can also use a keystore that containing a self-signed certificate.

The  `mzsh keytool enable-tls` command is no longer available in Mediationzone 9.

Steps:
------

1.  Use `mzsh topo set` to set the value of the HTTP TLS Properties listed below in the Platform container.
    
    *   `mz.httpd.security`
        
    *   `mz.httpd.security.keystore`
        
    *   `mz.httpd.security.keystore.password`
        
    *   `mz.httpd.security.key.password`
        
2.  Change the URL schema in the **Platform** container.
    

:\]\]>

Example command:

This command will update the URL to platform in `$MZ_HOME/bin/mzsh`

3.  Change the URL schema in the **EC** container.
    

:\]\]>

Example command:

This command will update the URL to platform in `$MZ_HOME/bin/mzsh`

4.  Restart platform, desktop ui.
    

5.  Re-login legacy desktop and desktop ui with HTTPS.
    
6.  Access MediationZone Operations API with HTTPS.
    
7.  Make sure that the file `$MZ_HOME/bin/mzsh` in remote Execution Container and remote Desktop UI Container is updated to use HTTPS too.
    

If desktop UI is located in another remote container, then do the HTTP TLS Properties configuration mentioned in Step 1 in desktop UI container.