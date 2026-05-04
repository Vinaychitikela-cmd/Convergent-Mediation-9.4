This section describes the APN profile and agent. The agent is a processing agent available in real-time workflow configurations.

The APN agent allows push notifications to be sent to mobile devices using Apple certificates.

_An example of APN workflow_

The agent requires a profile containing configurations for the certificate, and needs to be provided with Title, Body, and Device token for the messages to be sent.

There are also two UDR types specific for the APN agent; `APNUDR` and `APNResult`.

note

**Note!**

The APN agent does not support HTTP Proxy.

**Note!**

The APN agent does not support HTTP Proxy.

Prerequisites
-------------

The user of this information should be familiar with:

*   Apple Push Notification Service ([https://developer.apple.com/notifications/](https://developer.apple.com/notifications/) )
    

* * *

This section has the following subsections: