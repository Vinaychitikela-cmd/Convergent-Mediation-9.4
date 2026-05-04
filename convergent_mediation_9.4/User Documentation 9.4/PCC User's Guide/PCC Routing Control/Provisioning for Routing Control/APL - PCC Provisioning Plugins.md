The provisioning functions include:

22falsedefaultlisttruenote

**Note!**

These functions can be used to interact with the PCC provisioning interface from APL.

**Note!**

These functions can be used to interact with the PCC provisioning interface from APL.

pccGetData
----------

Retrieves a specific UDR from the provisioning interface based on the stated UDR type and key.

### Parameters

**Parameter**

**Description**

`typename`

The fully qualified typename of the requested UDR. For information about available UDR types, see APL - PCC Provisioning Plugins.

`key`

The unique identifier of the requested UDR.

Returns:

The matching UDR or null, if no matching UDR was found.

**Example**

will retrieve a UDR of the type **PCC.Routing.Provisioning.Routing\_Details** with the key **3** .

pccListData
-----------

Retrieves a list with all the UDRs from the provisioning interface with the stated UDR type.

pccListData( string typename )\]\]>

### Parameters

**Parameter**

**Description**

`typename`

The fully qualified typename of the requested UDRs. For information about available UDR types, see APL - PCC Provisioning Plugins.

Returns:

A list containing all the UDRs of the requested type.

**Example**

notificationsList = pccListData ("PCC.Routing.Provisioning.Routing\_Details");\]\]>

will return a list named **notificationsList** with all the UDRs that have the type **PCC.Routing.Provisioning.Routing\_Details**.

pccCreateData
-------------

This function inserts a new UDR through the provisioning interface.

### Parameters

**Parameter**

**Description**

`udr`

The new UDR to insert. For information about available UDR types, see APL - PCC Provisioning Plugins.

Returns:

The created UDR or null if there was an error.

**Example**

will insert a new UDR named **created** through the provisioning interface.

pccUpdateData
-------------

This function updates a UDR through the provisioning interface.

### Parameters

**Parameter**

**Description**

`udr`

The UDR to update. For information about available UDR types, see APL - PCC Provisioning Plugins.

Returns:

The updated UDR, specified in the argument, or null if there was an error.

**Example**

will update the UDR named **created** through the provisioning interface.

pccDeleteData
-------------

This function deletes a UDR in the provisioning interface

### Parameters

**Parameter**

**Description**

`udr`

The UDR to delete. For information about available UDR types, see APL - PCC Provisioning Plugins.

Returns:

The deleted UDR, specified by the argument, or null if there was an error.

**Example**

will delete the UDR named **created** through the provisioning interface.

pccLastErrorCode
----------------

If any of the create, delete or update operations should fail, the error code can be retrieved with this method.

**Return code**

**Explanation**

200

Will be returned if the last operation was successful.

400

Will be returned if the object just created/updated is referring to one or more objects that are missing.

401

Will be returned if the delete operation failed because the object contains references from other objects.

402

This error code is only applicable for the pccCreateData function, and will be returned if the object already exists.

403

Will be returned if any of the functions pccGetData, pccUpdateData, or pccDeleteData are referring to a missing object.

500

Will be returned if there was an error trying to read/write to storage.

**Example**

will return 500.

pccLastErrorMessage
-------------------

If any of the create, delete or update operations should fail, a more detailed description of the error can be retrieved with this method.

### Parameters

**Parameter**

**Description**

Returns:

A description of the last error.

**Example**

If the last error code was 403,

will return a description of error code 403 for example, `Cannot find PCC.Routing.Provisioning.Use_Case with id 1001`.

**Example**

If the last error code was 500,

will return a description of error code 500 for example `Failed to verify Couchbase`.

**pccSetProvisioningArea**
--------------------------

Sets a provisioning working area for the workflow. There are two areas available, TEST and PROD.

### Parameters

**Parameter**

**Description**

`area`

The name of the area to work against. All delete, update, get and create operations will use this area. Must be one of the either TEST or PROD.

**Example**

will set area TEST as working area for the workflow.

pccGetProvisioningArea
----------------------

Retrieves the currently active area for the workflow.

### Parameters

**Parameter**

**Description**

Returns:

The name of the currently active provisioning area.

**Example**

If the currently active area for the workflow is TEST,

will return "TEST".

pccCopyAreaData
---------------

Copies configurations from one area to another.

**Warning!**

This function will also clear the target area from all previous configurations before the new configurations are inserted.

### Parameters

**Parameter**

**Description**

`source`

The name of the source area.

`destination`

The name of the destination area.

`configurations`

The configurations that you want to copy, for example **PCC** (for all PCC configurations), **PCC.Routing\_Destination** (for only Routing configurations), **PCC.Use\_Case** (for only Use Case configurations), and so on.

Returns:

Null if the command succeeded or the error message if there was an error.

Example

will copy all the provisioned RoutingControl data from the area TEST to the area PROD.

If you want to copy all PCC related data, you can enter `("TEST","PROD","PCC")`.

pccClearArea
------------

Clears an area. All content in the area will be deleted.

### Parameters

**Parameter**

**Description**

`area`

The name of the area to clear.

Returns:

Null if the command succeeded or the error message if there was an error.

**Example**

will clear the area TEST from old PCC configurations for periods.

If you want to delete all PCC related data, you can enter `("TEST","PCC")`.