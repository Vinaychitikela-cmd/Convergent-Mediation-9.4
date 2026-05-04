In the Kafka profile configuration, you define which Kafka broker to consume messages from or produce messages to, if security should be applied, and if other specific settings for communication are needed.

Configuration
=============

To create a new Kafka profile configuration, click the **New Configuration** button and select **Kafka Profile** from the **Configurations** dialog.

The Kafka profile configuration contains two tabs; **Connectivity** and **Advanced**.

Connectivity tab
----------------

The **Connectivity** tab is displayed by default when creating or opening a Kafka profile.

_Kafka profile configuration - Connectivity tab_

The **Connectivity** tab contains the following settings:

**Setting**

**Description**

Host

The hostname of the Kafka broker.

Port

The port of the Kafka broker.

Security Profile

If you want to have a secure connection, click **Browse…** to select a Security profile with the certificate and configuration you want to use, see Security Profile.

Advanced tab
------------

In the **Advanced** tab, you can configure properties for optimizing the performance of the Kafka Producer and Consumer. The **Advanced** tab contains two tabs; **Producer** and **Consumer**.

### Producer tab

In the **Producer** tab, you can configure the properties of the Kafka forwarding agent. 

_Kafka profile configuration - Producer tab in the Advanced tab_

For information on how to configure the properties for SSL and Kerberos, search for specific documentation here: [https://docs.cloudera.com/cdp-private-cloud-base/7.3.1/howto-security.html](https://docs.cloudera.com/cdp-private-cloud-base/7.3.1/howto-security.html)

notee85b477d-2552-4a92-8ec8-01f9c1f34ada

**Note!**

Once you have edited the JAAS file required for Kerberos, restart the EC to register the changes made.

**Note!**

Once you have edited the JAAS file required for Kerberos, restart the EC to register the changes made.

note70313fd7-7dd3-437f-ace2-59159de4b70c

**Note!**

If you make any changes to the security configuration of the Kafka Producer, any topics in use must be recreated before they can be used.

**Note!**

If you make any changes to the security configuration of the Kafka Producer, any topics in use must be recreated before they can be used.

For further information on the properties, see [https://kafka.apache.org](https://kafka.apache.org).

### Enabling compression for Kafka

Compression for messages sent to Kafka brokers can now be enabled from the **Advanced producer properties**. The compression codec utilized by the system follows the standard Kafka library, where Gzip, Lz4, and Snappy are supported.

To enable compression, just add the property `compression.type` into the **Advanced producer properties** and add the value, `gzip`, `lz4`, `snappy` or, none.

### Consumer tab

In the **Consumer** tab, you can configure the properties of the Kafka collection agent.

_Kafka profile configuration - Consumer tab in the Advanced tab_

See the text in the **Advanced consumer properties** field for further information about the properties.