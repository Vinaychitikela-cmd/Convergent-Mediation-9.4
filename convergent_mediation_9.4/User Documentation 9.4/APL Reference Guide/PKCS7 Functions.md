These functions support the signing of data using CMS signature. See the JDK product documentation for information about using keytool in different scenarios.

The following functions for PKCS7 described here are:

1

loadPKCS7Certificate
====================

Loads the stated PKCS7 certificate.

**Parameter**

**Description**

`keyStorePath`

The path to the Java keystore file to be used

`keyAlias`

The alias for the certificate

`keyStorePassword`

The password for the keystore

`signatureAlgorithm`

The algorithm to be used for signing

Returns

Nothing

**Hint!**

It is recommended that you use this function in the `initialize` function block. 

signPKCS7
=========

Signs a bytearray using the previously loaded PKCS7 certificate.

**Parameter**

**Description**

`content`

A bytearray of the content to be signed with the certificate loaded by the `loadPKCS7Certificate` function.

Returns

A bytearray with the signed content.

**Example - Using signPKCS7**