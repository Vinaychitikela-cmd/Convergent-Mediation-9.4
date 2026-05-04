The following functions may be used in the aggregation APL code. All functions described in the Analysis Agent section in the Desktop user's guide are also available.

The following functions for aggregation APL code described here are:

1

sessionMirror - Couchbase Storage Only
======================================

This function retrieves a list of sessions from the storage specified by the Mirror Profile.

sessionMirrors ( session)\]\]>

**Parameter**

**Description**

`session`

This is a built-in variable. For information about `session`, see Variables.

Returns

A list of mirror sessions.

note**Note!**

The return value always contains one element. The use of the `list` data type serves to support future requirements. **Note!**

The return value always contains one element. The use of the `list` data type serves to support future requirements. 

**Example - Using sessionMirror**

allMirrorSessions = sessionMirrors(session); // Do not use sessionMirrorLastErrorCode // in asynchronous mode. if (0 == sessionMirrorLastErrorCode()) { Default.session.session aggregateTotal = udrClone(session); aggregateTotal.total\_duration = session.total\_duration + getTotalDuration(allMirrorSessions); debug(aggregateTotal.total\_duration); } else { logError("sessionMirrorLastErrorCode:" + sessionMirrorLastErrorCode() + "sessionMirrorLastErrorMessage:" +sessionMirrorLastErrorMessage()); } } timeout{ list allMirrorSessions = sessionMirrors(session); // Do not use sessionMirrorLastErrorCode // in asynchronous mode. if (0 == sessionMirrorLastErrorCode()) { Default.session.session aggregateTotal = udrClone(session); aggregateTotal.total\_duration = session.total\_duration + getTotalDuration(allMirrorSessions); debug(aggregateTotal); } else { logError("sessionMirrorLastErrorCode:" + sessionMirrorLastErrorCode() + "sessionMirrorLastErrorMessage:" +sessionMirrorLastErrorMessage()); } } int getTotalDuration( list allSessions) { int total\_duration = 0; if (1 == listSize(allSessions)) { Default.session.session s = (Default.session.session)listGet(allSessions, 0); total\_duration = s.total\_duration; } return total\_duration;\]\]>

sessionMirrorLastErrorCode - Couchbase Storage Only
===================================================

This function returns the error code from the last call to `sessionMirrors` function.

note

**Note!**

You should only use `sessionMirrorLastErrorCode` when asynchronous mode is disabled, which is the default setting. In asynchronous mode, errors are handled by the Aggregation agent and are not available in APL. For more information about using asynchronous mode, see Aggregation Agent in the Desktop user's guide.

**Note!**

You should only use `sessionMirrorLastErrorCode` when asynchronous mode is disabled, which is the default setting. In asynchronous mode, errors are handled by the Aggregation agent and are not available in APL. For more information about using asynchronous mode, see [Aggregation Agent](/wiki/spaces/MD94/pages/352108254/Aggregation+Agent) in the Desktop user's guide.

Since `sessionMirrors` does not return error codes and generally does not cause runtime errors, `sessionMirrorLastErrorCode` or `sessionMirrorLastErrorMessage` should be called after each operation to validate success.

**Parameter**

**Description**

Returns

0 - All operations were successful.  
1 - An operation resulted in an unknown error.  
4 - A temporary failure occurred.  
5 - An operation timed out.

sessionMirrorLastErrorMessage - Couchbase Storage Only
======================================================

This function returns the error message from the last call to `sessionMirrors` function.

note

**Note!**

You should only use `sessionMirrorLastErrorMessage` when asynchronous mode is disabled, which is the default setting. In asynchronous mode, errors are handled by the Aggregation agent and are not available in APL. For more information about using asynchronous mode, see Aggregation Agent in the Desktop user's guide.

**Note!**

You should only use `sessionMirrorLastErrorMessage` when asynchronous mode is disabled, which is the default setting. In asynchronous mode, errors are handled by the Aggregation agent and are not available in APL. For more information about using asynchronous mode, see [Aggregation Agent](/wiki/spaces/MD94/pages/352108254/Aggregation+Agent) in the Desktop user's guide.

Since `sessionMirrors` does not return error codes and generally does not cause runtime errors, `sessionMirrorLastErrorCode` or `sessionMirrorLastErrorMessage` should be called after each operation to validate success.

**Parameter**

**Description**

Returns

An error message, or null if no error has occurred

**Example - Using sessionMirrorLastErrorMessage**

allMirrorSessions = sessionMirrors(session); if (0 == sessionMirrorLastErrorCode()) { //No error } else { logError("sessionMirrorLastErrorCode:" + sessionMirrorLastErrorCode() + "sessionMirrorLastErrorMessage:" +sessionMirrorLastErrorMessage()); } }\]\]>

sessionRemove - Batch and Real-Time
===================================

Removes the current session.

This function must be called when a session is considered to be closed and a new UDR has been emitted, or when a session is considered to be closed due to an expired timeout.

**Parameter**

**Description**

_session_

This is a built-in variable. For information about `session`, see Variables.

sessionTimeout - Batch and Real-Time
====================================

Sets a time limit to call the timeout function block or, if not available, the `consume` block, within the number of seconds specified, or at an exact time. Only one timeout per session may exist, thus if a subsequent call to this function is made, the old timeout is cancelled.

Timeouts are not always called at the exact time stated. See Aggregation Agent in the Desktop user's guide for details on when the time limit is actually invoked.

The timeout for a session is cleared each time the consume or timeout function blocks are called.

**Parameter**

**Description**

`session`  

This is a built-in variable. For information about `session`, see Variables.

_timeoutSeconds_

Number of seconds. If set to 0 (zero) or? `null`, the timeout is removed. This is? useful if it is desired to reset the timeout to the default? timeout. If set to a negative value, the session will be outdated

**Parameter**

**Description**

`session`

This is a built-in variable. For information about `session`, see Variables.

_timeoutDate_

An exact date. If set to `null`, the timeout is removed. This is useful if it is desired to reset the timeout to the default timeout.

If set to a passed date, the session will be outdated.