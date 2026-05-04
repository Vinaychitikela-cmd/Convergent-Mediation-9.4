The Distributed Storage Profile enables you to access a distributed storage solution from APL without having to provide details about its type or implementation.

The APL functions described in this section use a key-value model to read, store and remove data via the specified profile. The functions can optionally use sessions that are either committed or rolled back in order to secure transaction consistency.

The following functions for Distributed Storage described here are:

22

Initializing Storage
====================

dsInitStorage
-------------

The `dsInitStorage` function returns a Distributed Storage Profile object that is used in subsequent APL calls to distributed storage functions.

**Parameter**

**Description**

_profid_

A string containing a reference to a Distributed Storage Profile.

Returns

A Distributed Storage Profile object.

**Example - Using dsInitStorage**

note

**Note!**

The `dsInitStorage` function must be used in the initialize block and not consume block.

**Note!**

The `dsInitStorage` function must be used in the initialize block and not consume block.

Storing and Removing Data
=========================

The following functions  enable you to perform changes on data in a distributed storage:

*   `dsStore`
    
*   `dsStoreUdr`
    
*   `dsStoreMany`
    
*   `dsStoreManyUdrs`
    
*   `dsRemove`
    
*   `dsRemoveMany`
    

dsStore
-------

The `dsStore` function stores a key-value pair in a distributed storage.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_key_

The key of a key-value pair.

_value_

The value of a key-value pair.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to store data in non-transaction mode. If the identifier is set the transaction is completed by calling dsCommitTransaction.

Returns

Nothing.

**Example - Using dsStore**

dsStoreUdr
----------

The `dsStoreUdr` function stores a key-value pair in a distributed storage.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_key_

The key of a key-value pair.

_myUDR_

The UDR to be stored.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to store data in non-transaction mode. If the identifier is set the transaction is completed by calling dsCommitTransaction.

Returns

Nothing.

**Example - Using dsStoreUDR**

dsStoreMany
-----------

The `dsStoreMany` function stores a set of key-value pairs in a distributed storage.

values, any transid)\]\]>

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_values_

The key-value pairs to store.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to store data in non-transaction mode. If the identifier is set the transaction is completed by calling dsCommitTransaction.

Returns

Nothing.

**Example - Using dsStoreMany**

myValues = mapCreate(string, bytearray); bytearray value1; bytearray value2; strToBA(value1, "abc"); mapSet(myValues,"first", value1); strToBA(value2, "def"); mapSet(myValues,"second", value2); dsStoreMany(storage, myValues, null); if(null != dsLastErrorMessage()) { //Error Handling } }\]\]>

dsStoreManyUdrs
---------------

The `dsStoreManyUdrs` function stores a set of key-value pairs in a distributed storage.

myUDRs, any transid)\]\]>

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_myUDRs_

The key-value pairs to store.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to store data in non-transaction mode. If the identifier is set the transaction is completed by calling dsCommitTransaction.

Returns

Nothing.

**Example - Using dsStoreManyUDRs**

myUDRs = mapCreate(string, drudr); default.dataUDR udr1 = udrCreate(default.myultra.dataUDR); mapSet(myUDRs,"first", udr1); default.dataUDR udr2 = udrCreate(default.myultra.dataUDR); mapSet(myUDRs,"second", udr2); dsStoreManyUdrs(storage, myUDRs, null); if(null != dsLastErrorMessage()) { //Error Handling } }\]\]>

dsCommand
---------

note

**Note!**

This function is only valid for Couchbase.

**Note!**

This function is only valid for Couchbase.

The `dsCommand` function stores data with a Time To Live (TTL) on the entry by updating the ‘expiration’ field for data in Couchbase, meaning it will be removed when it gets too old.

You can also use the `dsCommand` to extend the expiration field of the data in Couchbase using the “touch” action.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_action_

The action you want to perform, “ttlStore” for storing UDRs with TTL or “touch“ to extend the TTL.

_key_

The key of a key-value pair.

_ttl_

Time To Live in seconds.

myUDR

The UDR to be stored.

Returns

Nothing.

**Example - Using dsCommand**

dsRemove
--------

The `dsRemove` function removes a key-value pair, identified by a key, from a distributed storage.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_key_

The key of the key-value pair to remove.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to remove data in non-transaction mode. If the identifier is set the transaction is completed by calling dsCommitTransaction.

Returns

Nothing.

**Example - Using dsRemove**

dsRemoveMany
------------

The `dsRemoveMany` function removes a list of key-value pairs, identified by a list of keys, from a distributed storage.

keys, any transid)\]\]>

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_keys_

The keys of the key-value pairs to remove.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to remove data in non-transaction mode. If the identifier is set the transaction is completed by calling dsCommitTransaction.

Returns

Nothing.

**Example - Using dsRemoveMany**

myKeys = listCreate(string); int i = 0; // It is assumed here that "KEY0", "KEY1".."KEY9" // are already stored. while (i < 10) { listAdd(myKeys, "KEY" + (i)); i = i + 1; } dsRemoveMany(storage, myKeys, null); if(null != dsLastErrorMessage()) { //Error Handling } }\]\]>

Reading Data
============

The following functions  enable you to read data from a distributed storage.

*   `dsRead`
    
*   `dsReadUdr`
    
*   `dsReadMany`
    
*   `dsReadManyUdrs`
    

dsRead
------

The `dsRead` function reads a value, identified by a key, from a distributed storage.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_key_

The key of a key-value pair.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to read data in non-transaction mode. If the identifier is set, the read key-value pair is locked for other transactions untildsCommitTransaction or dsRollbackTransaction is called.

Returns

A bytearray containing the value of a key-value pair.

**Example - Using dsRead**

dsReadUdr
---------

The `dsReadUdr` function reads a set of UDRs, identified by a list of keys, from a distributed storage.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_key_

The key of a key-value pair.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to read data in non-transaction mode. If the identifier is set, the read key-value pair is locked for other transactions untildsCommitTransaction or dsRollbackTransaction is called.

Returns

A UDR identified by the key parameter.

**Example - Using dsReadUDR**

dsReadMany
----------

The dsReadMany function reads a set of key-value pairs, identified by a list of keys, from a distributed storage.

dsReadMany( any profid, list keys, any transid)\]\]>

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_keys_

The keys of the key-value pairs to be read.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to read data in non-transaction mode. If the identifier is set, the read key-value pairs are locked for other transactions untildsCommitTransaction or dsRollbackTransaction is called.

Returns

A map containing the key-value pairs.

**Example - Using dsReadMany**

myKeys = listCreate(string); int i = 0; // It is assumed here that "KEY0", "KEY1".."KEY9" // are already stored. while (i < 10) { listAdd(myKeys, "KEY" + (i)); i = i + 1; } map myMap = mapCreate(string, bytearray); myMap = dsReadMany(storage, myKeys, null); if(null != dsLastErrorMessage()) { //Error Handling } }\]\]>

dsReadManyUdrs
--------------

The `dsReadManyUdrs` function reads a key-value map, identified by a key, from a distributed storage.

dsReadManyUdrs( any profid, list< string keys, any transid)\]\]>

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_keys_

The keys of the key-value pairs to be read.

_transid_

The transaction identifier that is returned by dsBeginTransaction. Use a null value to read data in non-transaction mode. If the identifier is set, the read key-value pairs are locked for other transactions untildsCommitTransaction or dsRollbackTransaction is called.

Returns

A map containing the key-value pairs.

**Example - Using dsReadManyUDRS**

myKeys = listCreate(string); int i = 0; // It is assumed here that "KEY0", "KEY1".."KEY9" // are already stored. while (i < 10) { listAdd(myKeys, "KEY" + (i)); i = i + 1; } map myUdrMap = mapCreate(string, default.myultra.dataUDR); myUdrMap = dsReadManyUdrs(storage, myKeys, null); if(null != dsLastErrorMessage()) { //Error Handling } }\]\]>

Transaction Functions
=====================

The following functions provide transaction safety by performing commit or rollback on a set of calls to a Distributed Storage Profile:

*   `dsBeginTransaction`
    
*   `dsCommitTransaction`
    
*   `dsRollbackTransaction`
    

dsBeginTransaction
------------------

The `dsBeginTransaction` function begins a new transaction and returns an object that can be used in subsequent APL calls to distributed storage functions.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

Returns

A transaction identifier.

dsCommitTransaction
-------------------

The `dsCommitTransaction` function ends a transaction and commits changes that has been made using the specified transaction identifier.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_transid_

The transaction identifier that is returned by dsBeginTransaction.

Returns

Nothing.

**Example - Using dsCommitTransaction**

dsRollbackTransaction
---------------------

The `dsRollbackTransaction` function ends a transaction and reverts changes that has been made using the specified transaction identifier.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_transid_

The transaction identifier that is returned by dsBeginTransaction.

Returns

Nothing.

**Example - Using dsRollbackTransaction**

Iterator Functions
==================

The following functions  are used for traversing through a set of keys in a distributed storage:

*   `dsCreateKeyIterator`
    
*   `dsCreateREKeyIterator`
    
*   `dsGetNextKey`
    
*   `dsDestroyKeyIterator`
    

dsCreateKeyIterator
-------------------

note

**Note!**

This iterator function is only valid for Couchbase.

**Note!**

This iterator function is only valid for Couchbase.

The `dsCreateKeyIterator` function creates an iterator object that is used in subsequent APL calls to other iterator functions.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_startkey_

The key to start iterating at.

_stopkey_

The key to finish iterating at.

Returns

An iterator object used in subsequent APL calls to dsGetNextKey and dsDestroyKeyIterator.7.5.2. dsGetNextKey.

dsCreateREKeyIterator
---------------------

note

**Note!**

This iterator function is only valid for Redis.

**Note!**

This iterator function is only valid for Redis.

The `dsCreateREKeyIterator` function creates an iterator object that is used in subsequent APL calls to other iterator functions.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_searchpattern_

A search pattern which may include wild card '\*'.

Returns

An iterator object used in subsequent APL calls to dsGetNextKey and dsDestroyKeyIterator.

dsGetNextKey
------------

The `dsGetNextKey` function gets the next available key from a distributed storage using an iterator object. Each subsequent call to the function returns the next key in the iterator's range.

**Parameter**

**Description**

_profid_

The Distributed Storage Profile.

_iterator_

The iterator object returned by dsCreateKeyIterator.

Returns

The key of a key-value pair. A null value is returned if a key cannot be found.

**Example - Using dsCreateKeyIterator**

dsDestroyKeyIterator
--------------------

The `dsDestroyKeyIterator` function destroys an iterator object created with dsCreateKeyIterator in order to free up memory. It is good practice to always include a call to this function in the APL code though it may not be required for all types of storage.

**Parameter**

**Description**

_profid_

The Distributed Storage profile.

_iterator_

The iterator object returned by dsCreateKeyIterator.

Returns

Nothing

Error Handling
==============

dsLastErrorMessage
------------------

The `dsLastErrorMessage` function returns the error message from the last call to a distributed storage function. Distributed storage functions that are not used for error handling, do not return error codes and generally do not cause runtime errors. For this reason, The dsLastErrorMessage function must be called after each operation to validate success.

**Parameter**

**Description**

Returns

An error message, or null if no error has occurred since the last call to this function. The content of message depends on the type of profile that is used with the Distributed Storage profile. For example, with a Couchbase profile, the error message is identical to the error message exposed by the Couchbase API.