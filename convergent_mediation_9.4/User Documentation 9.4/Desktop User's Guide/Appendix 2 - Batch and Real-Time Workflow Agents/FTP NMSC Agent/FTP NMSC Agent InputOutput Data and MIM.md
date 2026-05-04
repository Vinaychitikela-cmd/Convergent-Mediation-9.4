Input/Output Data
=================

The agent consumes bytearray types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see [Administration and Management in Legacy Desktop](https://infozone.atlassian.net/wiki/spaces/MD91/pages/23373466/Administration+and+Management+in+Legacy+Desktop).

Published MIMs
--------------

 

MIM Parameters

Description

File Creation Timestamp

A parameter that contains a time stamp, that indicates when the file has been created. The value originates from the Data Storage Control File and is expressed in local time.

Data type `date`, set as defined in the MIM type `header`.

File Retrieval Timestamp

A parameter that contains a time stamp that indicates when the file transfer starts.

Data type `date`, set as defined in the MIM type `header`.

Source Filename

A parameter that contains the name of the file that is currently being processed, as defined at the source.

Type `string`, set in the MIM type `header`.

Source Host

The IP address or host name of the switch.

Source Username

The name of the logged-in user.

Source Pathname

The value of the directory where the control files will be read.

Accessed MIMs
-------------

No MIM values are accessed by this agent.