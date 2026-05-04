Input/Output Data
-----------------

The Input/Output data is the type of data that an agent expects and delivers.

The agent produces UDR types in accordance with the Decoder tab settings.

MIM
---

For information about the MIM and a list of the general MIM parameters, see Administration and Management in Legacy Desktop.

### Publishes

**MIM Value**

**Description**

_Cancel Data Count (long)_

The number of received `Cancel Data Record Packet` requests.

_Data Record Count (long)_

The number of received `Send Data Record Packet` requests.

_Duplicate Message Count (long)_

The number of received duplicates.

_Last Request Timestamp (long)_

This MIM value contains the timestamp for the last received packet.

_Latest Message Arrival (list)_

This MIM value contains a list of the server port, message type, and arrival timestamp contained in `GTPMessageStat` UDRs.

_Message Error Count (long)_

The number of received erroneous messages.

_Out of Sequence Count (long)_

The number of received records that are not in sequence.

_Possible Duplicate Count (long)_

The number of received `Send possibly duplicated Data Record Packet` requests.

_Release Data Count (long)_

The number of received `Release Data Record Packet` requests.

### Accesses

The agent does not access any MIM parameters.