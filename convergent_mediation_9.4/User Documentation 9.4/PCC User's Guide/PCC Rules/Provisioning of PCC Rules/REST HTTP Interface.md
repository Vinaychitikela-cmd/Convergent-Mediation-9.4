Provisioning is supported via a REST HTTP Interface which is implemented using the standard HTTP methods  `GET`, `PUT`, `POST` and `DELETE`. The interface supports XML and JSON formats, and enables external systems to provision and update Rules.

The REST HTTP Interface runs on the EC Web Interface and is started when the EC process is started. Authentication is performed against the Platform, if possible. If the Platform is unreachable, the user is authenticated against the locally defined user (configured in  EC web interface properties).

The UDRs available in the Rules REST Interface are:

*   RulesMapping
    
*   PCC\_Rule
    
*   QoS\_Information
    
*   Charging\_Rule
    
*   Static\_Rule
    

To retrieve one UDR:

:/PCRF/Rules///\]\]>

To retrieve all UDR of a certain type:

:/PCRF/Rules//\]\]>note

**Note!**

In the examples in this chapter, HTTP/1.0 have been used, but REST supports HTTP/1.1 as well.

**Note!**

In the examples in this chapter, HTTP/1.0 have been used, but REST supports HTTP/1.1 as well.

Creating a UDR
==============

A UDR can be created by sending data to the HTTP Interface using `POST` to the base URL for the UDR. The response will be the created UDR. Default format for the response is XML if nothing is specified. The format for the response is decided by the  `Accept`  HTTP header.

**Example Creating a Qos\_Information UDR in area PROD using XML**

0 0 0 1 100 100 100 1000 1000 1 \]\]>

**Example Creating a QoS Information\_UDR in area PROD using JSON**

Retrieving a UDR
================

The format for the response is determined by the  `Accept`  HTTP header.

**Retrieving a specific RulesMapping UDR in area PROD as JSON**

**Example output:**

**Retrieving all RulesMapping UDRs in area PROD as JSON**

**Example output:**

**Retrieving a specific PCC\_Rule UDR in area PROD as JSON**

**Example output:**

**Retrieving all PCC\_Rule UDRs in area PROD as JSON**

**Example output:**

**Retrieving a specific QoS\_Information UDR in area PROD as JSON**

**Example output:**

**Retrieving all QoS\_Information UDRs in area PROD as JSON**

**Example output:**

**Retrieving a specific Charging\_Rule UDR in area PROD as JSON**

**Example output:**

**Retrieving all Charging\_Rule UDRs in area PROD as JSON**

**Example output:**

**Retrieving a specific Static\_Rule UDR in area PROD as JSON**

**Example output:**

**Retrieving all Static\_Rule UDRs in area PROD as JSON**

**Example output:**

Updating a UDR
==============

Updates are made using  `PUT`.

**Example Updating QoS Information UDRs in area PROD using XML**

 HTTP/1.0 Content-Type: application/xml Content-Length: 251\]\]>

The format of the xml-data should be structured as follows:

0 0 0 1 100 100 100 1000 1000 1 \]\]>

Deleting a UDR
==============

Deleting a resource is done by using the  `DELETE` method.

**Example Deleting Rules UDR 2101 in area PROD**

Clearing an area
================

Clearing an area is done with a HTTP `DELETE` call to `<host>:<port>/PCRF/Rules/<source area>/admin/clear`.

**Example Clearing area TEST**

Copy one area to another
========================

Copying one area to another is done with a HTTP `PUT` call to `<host>:<port>/PCRF/Rules/<source area>/admin/copyArea?dest=<destination area>`. 

**Example Copying data from TEST to PROD**

Error codes
===========

There are several different codes that can be returned for the different operations.

For admin commands:

:/PCRF/Rules//admin/clear http://:/PCRF/Rules//admin/copyArea http://:/PCRF/Rules//admin/refresh\]\]>

**Error code**

**Description**

200

Will be returned if the last operation was successful.

500

Will be returned if there was an error.

When creating a UDR:

:/PCRF/Rules//\]\]>

**Error code**

**Description**

201

Will be returned if the UDR was created.

409

Will be returned if a UDR with the stated key already exists, or if there are dependencies missing.

415

Will be returned if the UDR key is of type string and the key is missing, or if the key type is incorrect.

500

Will be returned if the UDR requires references that are missing, or if there was an error.

When retrieving _one_ UDR:

:/PCRF/Rules///\]\]>

**Error code**

**Description**

200

Will be returned if the requested UDR was found.

204

Will be returned if there is no UDR with the stated ID.

500

If there was an error.

When retrieving _all_ UDRs:

:/PCRF/Rules//\]\]>

**Error code**

**Description**

200

Will be returned with an empty list or with a list containing the UDRs.

When updating a UDR:

:/PCRF/Rules///\]\]>

**Error code**

**Description**

200

Will be returned if the UDR was updated successfully.

408

Will be returned if the keys in the URL and the XML are different, or the key in the URL is set to "0".

409

Will be returned if the UDR requires references that are missing, or if there is not UDR with the stated key.

500

Will be returned if there was an error.

When deleting a UDR:

:/PCRF/Rules///\]\]>

**Error code**

**Description**

200

Will be returned if the UDR was deleted successfully.

204

Will be returned if there is no UDR with the stated ID.

409

Will be returned if the UDR is referenced by another UDR.

500

Will be returned if there was an error.