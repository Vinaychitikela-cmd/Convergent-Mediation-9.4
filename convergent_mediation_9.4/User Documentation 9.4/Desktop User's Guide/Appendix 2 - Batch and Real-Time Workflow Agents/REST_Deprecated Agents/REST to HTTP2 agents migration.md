REST Client and Server agents are deprecated and will be removed in future MediationZone releases. It is recommended to migrate workflows using REST agents to HTTP/2 agents. This page highlights key considerations for the migration process.

REST Server
===========

### REST Server Profile No Longer Supported

The HTTP/2 Server does not support the REST Server Profile for defining endpoint URIs. Instead, we recommend implementing endpoint URI filtering rules directly in APL code. The table below illustrates a REST Server Profile migration example.

**REST Server**

**HTTP/2 Server**

The REST Server profile example below configures an endpoint URL path as `/api`.

For the equivalent functionality in the HTTP/2 Server, use an **Analysis agent** to define APL code that handles endpoint paths. Below is an example:

### OAuth 2.0 Authentication **Changes**

For OAuth 2.0 token authentication:

*   **REST Server**: Requires a JKS truststore.
    
*   **HTTP/2 Server**: Requires a public key in PEM format.
    

Steps to extract the public key from the JKS file:

1.  Convert JKS to PKCS12 format.
    

wide1800.jks \\ -destkeystore .p12 \\ -srcalias \\ -srcstoretype jks \\ -deststoretype pkcs12\]\]>

2.  Export the certificate from PKCS12 key.
    

wide1800.p12 -nokeys -out cert.pem\]\]>

3.  Extract the public key from the certificate.
    

wide1800

Once you have the public key, paste its content into the HTTP/2 Server agent configuration as shown below.

REST Client
===========

Multi-Host Support in HTTP/2 Client
-----------------------------------

### **Differences in Target Server Configuration**

**Feature**

**REST Client**

**HTTP/2 Client**

**Host Support**

Only supports a single destination host configured in the agent.

Supports multiple destination hosts, configured dynamically in APL code.

**Example of configuring a Destination Host in HTTP/2 Client**

### TLS and HTTP Protocol Version

#### **TLS Configuration**

**Feature**

**REST Client**

**HTTP/2 Client**

**TLS Connection**

Requires specifying `https://` in the connection string.

Configured programmatically using APL code.

**Example of enabling TLS in HTTP/2 Client**

#### **HTTP Protocol Version Support**

**Feature**

**REST Client**

**HTTP/2 Client**

**Protocol Version**

Only supports HTTP/1.1

Supports both HTTP/1.1 and HTTP/2 protocols. By default, the agent uses HTTP/2 if the version is not explicitly specified.

note

**Note!**

For more details on supported settings in the HTTP/2 UDR, refer to HTTP/2 UDRs.

**Note!**

For more details on supported settings in the HTTP/2 UDR, refer to [HTTP/2 UDRs](/wiki/spaces/MD94/pages/352176715/HTTP+2+UDRs).