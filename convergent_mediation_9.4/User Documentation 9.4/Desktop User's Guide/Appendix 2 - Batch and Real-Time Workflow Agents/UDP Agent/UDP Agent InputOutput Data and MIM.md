Input/Output Data
=================

The Input/Output data is the type of data an agent expects and delivers.

The agent receives UDP packets and produces UDRs in accordance with the settings in the **Decoder** tab. If responses are sent back to the host, the agent consumes Packet UDRs.

MIM
===

MIMtrue

The agent publishes the following MIM parameter:

**MIM Value**

**Description**

UDRs (long)

This MIM parameter contains the number of received UDRs.

`UDRs` is of the `long` type and is defined as a _global_ MIM context type. The string values in the map contain the host-names of the peers.