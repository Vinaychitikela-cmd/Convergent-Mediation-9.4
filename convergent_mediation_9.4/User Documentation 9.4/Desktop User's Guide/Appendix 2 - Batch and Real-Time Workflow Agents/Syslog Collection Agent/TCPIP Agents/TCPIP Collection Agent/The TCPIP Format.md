When the configuration settings **Allow Multiple Connections** and **Send Response** are enabled, the collector expects UDRs as replies from the APL agent. To support this, your internal format must extend the built-in `TCPIPUDR` class, and your mappings must reflect this structure.

See [https://infozone.atlassian.net/wiki/x/Cdn9F](https://infozone.atlassian.net/wiki/x/Cdn9F) for a different example.

**Example - APL structure to extend the TCP/IP format**

The following example demonstrates the required structure when both **Allow Multiple Connections** and **Send Response** are enabled. It shows how to extend your internal format with the built-in TCP/IP format (TCPIPUDR), and how to set up the mapping and decoder.

text