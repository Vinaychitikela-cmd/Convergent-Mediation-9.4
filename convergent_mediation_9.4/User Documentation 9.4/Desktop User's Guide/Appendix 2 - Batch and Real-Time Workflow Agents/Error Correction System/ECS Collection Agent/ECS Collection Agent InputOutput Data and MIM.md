Input/Output Data
-----------------

The input/output data is the type of data an agent expects and delivers.

The agent produces data depending on the data type of the reprocessing group.

**Data Type**

**Description**

UDRs

The selected types under Routed Types. If no types are selected, the generic drudr type is produced.

Batch

Produces bytearray types.

MIM
---

MIMtrue

### Publishes - UDR

**MIM Parameter**

**Description**

Search Filter Used

This MIM parameter contains the name of the selected filter when having selected to collect data from a saved filter.

### Publishes - Batch

**MIM Parameter**

**Description**

Originating Workflow

This MIM parameter contains the name of the workflow that canceled the batch.

Originating Agent

This MIM parameter contains the name of the agent that canceled the batch.

Database ID

This MIM parameter contains the ID of the batch as assigned in the ECS Inspector. See the Db ID column.

Source File Size

This MIM parameter contains the original size of the canceled batch.

<error UDR fields>

This MIM parameter contains all field values in the error UDR associated with the **Reprocessing Group**.

### Accesses

The agent does not itself access any MIM resources.