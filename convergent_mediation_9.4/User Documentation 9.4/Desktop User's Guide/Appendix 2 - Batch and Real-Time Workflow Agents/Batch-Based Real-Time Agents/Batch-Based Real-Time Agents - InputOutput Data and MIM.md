Input/Output Data
=================

The Input/Output data is the type of data an agent expects and delivers.

The agent produces UDRs in accordance with the Decoder tab, along with BeginBatch, EndBatch, and CancelBatch UDRs (see Batch-Based Real-Time Agents - UDR Types).

MIM
===

MIMtrue

Publishes
---------

The following MIM parameters are published at the agent level:

**MIM Parameter**

**Description**

_Batch Cancelled_

This MIM parameter states if the current batch has been cancelled.

`Batch Cancelled` is defined as a _global_ MIM.

_Batch Count_

This MIM parameter contains a unique sequence number that will be associated with each batch processed by the workflow. This value is increased by 1 up to 263 and is saved between workflow invocations.

`Batch Count` is defined as a _global_ MIM.

_Batch Duration_

This MIM parameter contains the time it took to process a batch. This value is updated during processing.

`Batch Duration` is defined as a _global_ MIM.

_Batch End Time_

This MIM parameter contains the end time for the processing of a batch.

`Batch End Time` is defined as a _global_ MIM.

_Batch Start Time_

This MIM parameter contains the start time for the processing of a batch.

`Batch Start Time` is defined as a _global_ MIM.

_Transaction ID_

Each batch closed will receive a unique transaction ID, cancelled batches as well. This MIM parameter contains the unique transaction ID.

`Transaction ID` is defined as a _global_ MIM.

Accesses
--------

The agent does not itself access any MIM resources.