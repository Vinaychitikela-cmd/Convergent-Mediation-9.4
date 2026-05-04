Input/Output Data
-----------------

The Input/Output data is the type of data that an agent expects and delivers.

The agent produces UDR types by the Decoder tab settings. If you have not configured this tab, the agent produces UDRs of the type GTPCollectionUDR.

The agent also produces GTPEchoRequestUDR.

Meta Information Model
----------------------

MIMtrue

### Publishes

**MIM Value**

**Description**

Cancel Data Count (long)

The number of received Cancel Data Record Packet requests.

Data Record Count (long)

The number of received Send Data Record Packet requests.

Duplicate Message Count (long)

The number of received duplicates.

Last Request Timestamp (long)

This MIM value contains the timestamp for the last received packet.

Message Error Count (long)

The number of received errorneous messages.

Out of Sequence Count (long)

The number of received records which are not in sequence.

Possible Duplicate Count (long)

The number of received Send possibly duplicated Data Record Packet requests.

Release Data Count (long)

The number of received Release Data Record Packet requests.

### Accesses

The agent does not access any MIM parameters.