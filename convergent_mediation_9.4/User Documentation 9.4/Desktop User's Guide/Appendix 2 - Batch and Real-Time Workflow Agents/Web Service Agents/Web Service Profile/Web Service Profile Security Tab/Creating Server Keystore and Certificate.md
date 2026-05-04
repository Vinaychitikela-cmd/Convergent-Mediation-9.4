After generating the CA, the next step is to generate a key pair for the server/service.

1.  Run the following command:
    
    `alias` = name of the key, for example, `server`   
    `keystore` = name of the keystore, for example, `server.jks`
    

note

**Note!**

When prompted for first and last name, the hostname where the certificate is valid should be entered, for example, localhost. Other values can be anything.

**Note!**

When prompted for first and last name, the hostname where the certificate is valid should be entered, for example, localhost. Other values can be anything.

2.  Generate a Certificate Signing Request (CSR) so that we can get server's certificate signed using a CA.
    
3.  Get the certificate signed by our the CA, Test CA in this example. See Setting Up a Certificate Authority on how to set up a CA.
    

note

**Note!**

`CA`, `CAkey` and `CAserial` are files generated when setting up the CA.When prompted for first and last name, the hostname where the certificate is valid should be entered, for example, localhost. Other values can be anything.

**Note!**

`CA`, `CAkey` and `CAserial` are files generated when setting up the CA.When prompted for first and last name, the hostname where the certificate is valid should be entered, for example, localhost. Other values can be anything.

4.  Import the Test CA root self signed certificate in server key store as a trusted certificate.
    
5.  Import server's certificate signed by Test CA in server key store with the same alias name that was used to generate the key pair during genkey.