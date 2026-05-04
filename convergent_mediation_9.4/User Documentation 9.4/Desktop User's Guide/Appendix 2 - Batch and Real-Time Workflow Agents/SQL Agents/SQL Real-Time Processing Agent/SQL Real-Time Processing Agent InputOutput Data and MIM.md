Input/Output Data
-----------------

The Input/Output data is the type of data an agent expects and delivers.

The agent routes out `commitUDR`s every time a commit is performed. The frequency at which a commit is performed is determined by the configuration of the **Volume (UDRs)** and **Time (sec)** options, which you set in the SQL processing agent configuration dialog.

The following fields are included in the `commitUDR`:

**Field**

**Description**

`commitTimestamp (long)`

This field contains the timestamp in milliseconds when a commit occurs.

`lastUDR (DRUDR)`

This field is populated with the last UDR in the batch that was committed.

The agent routes out `errorUDR` or `errorUDRList` UDRs if an error occurs. See SQL Real-Time - Handling Erroneous UDRs.

MIM
---

MIMtrue

The SQL real-time processing agent does not access any MIM parameters, but it does publish the following:

**Field**

**Description**

_Agent Name (string)_

This MIM parameter contains the name of the SQL forwarding agent.

_Inbound UDRs (long)_

This MIM parameter contains the UDRs routed to the agent.

_No. of discarded expired UDRs (int)_

This MIM parameter contains the number of UDRs that have been discarded as they have exceeded the configured TTL.

_Outbound UDRs (long)_

This MIM parameter contains the UDRs routed from the agent.