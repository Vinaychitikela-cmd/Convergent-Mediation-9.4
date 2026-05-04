Agent Message Events
--------------------

Agent Event Descriptiontrue

No Agent Eventstrue

Debug Events
------------

Debug Event Descriptiontrue

The agent produces the following debug events:

**Event message**

**Description**

Connecting retries <number of retries>

Displayed when the agent is attempting to connect.

Connect attempt failed <reason for failure>

Displayed when a connection attempt has failed.

Wait <time interval> millis.

Displayed during the interval specified in the Reconnect Interval field after a failed reconnect attempt.

Setup successful.

Displayed when a connection has been successfully established.

Exceeded number of retries.

Displayed when the number of attempts specified in the Reconnect Attempts field has been exceeded.

Session state <session state>

Displayed when the session state changes.

`DELIVER_SM`

Displayed when `DELIVER_SM` UDRs are received.