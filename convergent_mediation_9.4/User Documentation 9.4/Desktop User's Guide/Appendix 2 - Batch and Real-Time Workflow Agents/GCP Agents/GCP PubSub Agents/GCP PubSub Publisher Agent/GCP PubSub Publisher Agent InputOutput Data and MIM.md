Input/Output Data
-----------------

This section includes information about the data type that the agent expects and delivers.

The agent produces bytearray types.

MIM
---

For information about the MIM and a list of the general MIM parameters, see [MIM](https://infozone.atlassian.net/wiki/display/MD9/L+-1.2+Administration+and+Management#L1.2AdministrationandManagement-meta_information_model).

### Publishes

The following MIM parameters are published at the agent level:

**Setting**

**Description**

messagesSent

This MIM parameter states that the messages have been sent but have not been notified by the PubSub service as successfully published.

messagesPublished

This MIM parameter states that the messages have been successfully published.

### Accesses

The agent does not access any MIM resources.