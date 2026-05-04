We support TLS/SSL handshaking for **one-way** authentication between a SAP CC client and SAP CC core server.

In **one-way** mode, only SAP CC Client validates the SAP CC Core Server to ensure that it receives data from the intended SAP CC Core Server. For implementing **one-way** mode, the SAP CC Core Server shares its _Certificate(s)_ with the SAP CC Client.

To allow SAP CC agents to connect to the SAP CC Core Server with TLS enabled, you must:

1.  Configure SAP CC Core Server with one-way authentication for the respective Instance and Services.
    
2.  Configure MediationZone Client to trust SAP CC Core Server.
    

Configure SAP CC Core Server
============================

To secure SAP CC Core Server communication service, follow this SAP Support page: [Secure an SAP CC Core Server communication service](https://ga.support.sap.com/dtp/viewer/index.html#/tree/2438/actions/32411:32412:35407:35408:35410:32417)

Before we can start configuring SAP CC Core Server, we need to know that SAP CC agents in MZ are connecting to the `Dispatcher` instance through the TCP-IP layer:

_SAP CC Architecture Diagram including SAP CM as a third party element._

note

### Note!

For more information, please read [Identifying services involved in the Client/Server communication](https://ga.support.sap.com/dtp/viewer/index.html#/tree/2438/actions/32411:32412:35407)

### Note!

For more information, please read [Identifying services involved in the Client/Server communication](https://ga.support.sap.com/dtp/viewer/index.html#/tree/2438/actions/32411:32412:35407)

For our case, you will turn on **one-way** for `ExternalSecure` targeted service on the `Dispatcher` instance.

**Example - SAP CC Core Servier Instance Map**

Example SAP CC Core Server Instance Map:

Configure SAP CC To Trust SAP CC Core Server
============================================

Take the SAP CC Core Server’s Public Certificate (**X.509v3** format encoded in **DER**), and configure in SAP CC client to trust the SAP CC Core Server.

One of the example method is using the `keytool` command to add this server certificate to client truststore, and use this truststore for your SAP CC agent.

**Example - Server Certificate**

Import the server certificate “_certificate.x509.pem_“ to generate “_client.truststore”_ file.

In the SAP CC agent, tick Enable Secured Connection checkbox and configure the following fields:

Keystore Path: /path/to/client.truststore

Keystore Password: examplepw

note

**Note!**

SAP CC agent will only support a Keystore that is in PKCS#12 format.

**Note!**

SAP CC agent will only support a Keystore that is in PKCS#12 format.