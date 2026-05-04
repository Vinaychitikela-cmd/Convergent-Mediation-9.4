With the SNMP OID profile, you can configure which OIDs, that is UDR types and fields, to poll, outside of the SNMP Request agent itself. This way, several agents can use the same configuration.

Configuration
-------------

To create a new SNMP OID profile configuration, click the **New Configuration** button in the upper left part in the Desktop, and then select **SNMP OID Profile** from the menu.

The SNMP OID profile configuration contains the following settings:

**Setting**

**Description**

SNMP Collection Profile

Select which SNMP Collection profile the OID profile should use.

Poll/Field/Instances

Add the UDR types and fields you want to have available for polling in this section, and select the **Poll** check box for the ones you want to poll.

Continuous requests for the specified OIDs will be sent out.

Do not enable this if you want to send out dynamic requests from APL to the OID by using the generated structure.

Adding UDR Fieldstrue