The runtime support is used for looking up the actual rules based on the references received with the mapper support.

The runtime support functions include:

*   `pccCreate`
    
*   `pccGetUdr`
    
*   `pccGetUdrList`
    

pccCreate
=========

This function creates a data set object that can be used with the `pccGetUdr` and `pccGetUdrList` functions described below.

Parameters
----------

**Parameter**

**Description**

`area`

The name of the area which the function is operating against.

Returns:

A data set object that can be used with the `pccGetUdr` or `pccGetUdrList` functions.

**Example**

will create a data set object that can be used with the `pccGetUdr` and `pccGetUdrList` functions against the PROD area.

pccGetUdr
=========

Retrieves a specific UDR based on the stated UDR type and key.

Parameters
----------

**Parameter**

**Description**

`typename`

The fully qualified typename of the requested UDR.

`key`

The reference to the requested UDR

`dataset`

The data set object that you want to use for retrieving the UDR. This field is optional, and if it is not used, the data set that was used last will be used for the retrieval.

Returns:

The matching UDR or null if no matching UDR was found.

**Example**

will retrieve a UDR of the type **PCRF.Rules.Provisioning.Static\_Rule** with the key **333**.

pccGetUdrList
=============

Retrieves a list with all the UDRs with the stated UDR type.

pccGetUdrList ( string typename \[, any dataset\] )\]\]>

Parameters
----------

**Parameter**

**Description**

`typename`

The fully qualified UDR typename of the requested UDRs.

`dataset`

The data set object that you want to use for retrieving the UDRs. This field is optional, and if it is not used, the data set that was used last will be used for the retrieval.

Returns:

A list containing all the UDRs of the requested type.

**Example**

rulesList = pccGetUdrList(ruleType);\]\]>

will return a list named rulesList with all the UDRs that have the type `ruleType`.