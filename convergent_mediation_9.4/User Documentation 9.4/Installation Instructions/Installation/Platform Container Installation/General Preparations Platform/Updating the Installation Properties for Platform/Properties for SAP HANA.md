For a SAP HANA database, set the following properties in install.xml. SAP recommends that SAP HANA be set up with TLS/SSL encryption enabled. For one way TLS/SSL, you only need to configure the **install.sap.ssl.encrypt**, **install.sap.ssl.truststore**, **install.sap.ssl.truststorepassword**, and **install.sap.ssl.hostnameincertificate** properties. For mutual authentication, you have to configure all the TLS/SSL properties.

See [https://help.sap.com/viewer/0eec0d68141541d1b07893a39944924e/2.0.04/en-US/02f21560bbc1495483373d266f7e1fc7.html](https://help.sap.com/viewer/0eec0d68141541d1b07893a39944924e/2.0.04/en-US/02f21560bbc1495483373d266f7e1fc7.html) for information on how to generate the certificate for SAP HANA

**Property**

**Description**

_install.sap.host_

Default value: `127.0.0.1`

This property specifies the IP address or hostname of the database instance.

_install.sap.db.name_

Default value: MZ

This property specifies the name of the SAP HANA database.

_install.sap.port.hdbsql_

Default value: `39013`

This property specifies the port that will be used for hdbsql client while provisioning the SAP HANA database.

i_nstall.sap.port.jdbc_

Default value: `39044`

This property specifies the port that will be used at runtime for jdbc connections to the SAP HANA tenant database.

_install.sap.instance.number_

Default value: `90`

This property specifies the SAP HANA instance number.

_install.sap.systemdb.name_

Default value: SYSTEMDB

This property specifies the SAP HANA System Database name.

_install.sap.tb.space.tab_

Default value: `row`

This property specifies the name of the tablespace to use to create the table in.

_install.sap.ssl.encrypt_

Default value: true

This property enables SAP HANA TLS/SSL encryption. If set to **true**, you must configure install.sap.ssl.truststore, install.sap.ssl.truststorepassword, and install.sap.ssl.hostnameincertificate.

_install.sap.ssl.truststore_

Default value: ""

This property specifies the location and filename of the java keystore format truststore file. This property needs to be configured for both one way or mutual authentication.

_install.sap.ssl.truststorepassword_

Default value: ""

This property specifies the truststore password. If no password is configured, you can set "" (empty string) as the value. This property needs to be configured for both one way or mutual authentication.

_install.sap.ssl.hostnameincertificate_

Default value: \*

This property specifies the hostname in the truststore certificate. You can use "\*" as the value if there is no hostname configured. This property needs to be configured for both one way or mutual authentication.

_install.sap.ssl.keystore_

Default value: ""

This property specifies the location and filename of the keystore file. This property is only used when enabling mutual authentication.

_install.sap.ssl.keystoretype_

Default value: ""

This property specifies the keystore type. It can be JKS or PKCS12. This property is only used when enabling mutual authentication. 

_install.sap.ssl.keystorepassword_

Default value: ""

This property specifies the password of the keystore. This property is only used when enabling mutual authentication. 

_install.sap.ssl.sslcryptoprovider_

Default value: ""

This property specifies the TLS/SSL provider for keystores such as OpenSSL. This property is only used when enabling mutual authentication.