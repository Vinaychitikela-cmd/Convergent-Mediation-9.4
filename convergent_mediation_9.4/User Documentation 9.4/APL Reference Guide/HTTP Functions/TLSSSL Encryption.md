This page explains how to configure MediationZone as an HTTP client to use these APL functions when the HTTP server is **TLS-enabled**.

*   `httpGetSecureURL`
    
*   `httpBinaryGetSecureURL`
    
*   `httpPostSecureURL`
    
*   `httpBinaryPostSecureURL`
    
*   `httpRequestSecureBasicAuth`
    
*   `httpRequestSecure`
    

When HTTP server is configured with **one-way SSL** server authentication, MediationZone uses its own truststore by default, which always trusts any server connection. You can use these functions immediately.

However, if you want to use your own truststore to validate the server, follow the steps in the section [Configure Java Truststore for Secure URL Functions](https://infozone.atlassian.net/wiki/spaces/MD94/pages/445808658/TLS+SSL+Encryption#Configure-Java-Truststore-for-Secure-URL-Functions).

When HTTP server is configured with **two-way SSL** server authentication, MediationZone needs to provide client certificate to server for validation, follow the steps in the section [Configure Java Keystore for Secure URL Functions](https://infozone.atlassian.net/wiki/spaces/MD94/pages/445808658/TLS+SSL+Encryption#Configure-Java-Keystore-for-Secure-URL-Functions). In two-way SSL server authentication, MediationZone needs to add HTTP server certificate to truststore to validate the server, follow the steps in the section [Configure Java Truststore for Secure URL Functions](https://infozone.atlassian.net/wiki/spaces/MD94/pages/445808658/TLS+SSL+Encryption#Configure-Java-Truststore-for-Secure-URL-Functions).

Configure Java Truststore for Secure URL Functions 
---------------------------------------------------

To validate the server certificate, and if you want to use a specific truststore, first add the server's public certificate to your custom truststore.

Example,

Then turn on the property `https.apl.userdefined.truststore` for the required EC to `true.` The default value of this property is `false`.

/pico:/val:config.properties.https.apl.userdefined.truststore true\]\]>

Example,

After setting the property `https.apl.userdefined.truststore` to `true`, use the `mzsh topo` command to set the following properties in the relevant ECs:

*   `https.apl.truststore_location` represents the location of the truststore.
    
*   `https.apl.truststore_passphrase` represents the passphrase for that truststore.
    

/pico:/val:config.properties.https.apl.truststore\_location $ mzsh topo set topo://container:/pico:/val:config.properties.https.apl.truststore\_passphrase \]\]>

Example,

You can do `mzsh topo open <ec name>` to view the properties that set into EC configuration file.

Example ec1.conf,

Configure Java Keystore for Secure URL Functions
------------------------------------------------

For server to validate client certificate, keystore is used to store HTTP Client’s credential.

To specify a Keystore file that you want to use, use the `mzsh topo` command to set the following properties in the relevant ECs:

*   `https.apl.keystore_location`  represents the location of the keystore.
    
*   `https.apl.keystore_passphrase`  represents the passphrase for that keystore.
    

/pico:/val:config.properties.https.apl.keystore\_location $ mzsh topo set topo://container:/pico:/val:config.properties.https.apl.keystore\_passphrase \]\]>

**Example**

You can do `mzsh topo open <ec name>` to view the properties that set into EC configuration file.

**Example ec1.conf**

The following command can be used to create a keystore with the Java keytool program.

note

**Note!**

The Keystore passphrase must be the same as the passphrase used by the certificate.

**Note!**

The Keystore passphrase must be the same as the passphrase used by the certificate.

See the JVM product documentation for more information about how to use the keytool.

note

**Note!**

**Restart Required**

After the configuration is done all affected processes need to be restarted. Use the following command:

**Note!**

**Restart Required**

After the configuration is done all affected processes need to be restarted. Use the following command:

mzsh restart ec1