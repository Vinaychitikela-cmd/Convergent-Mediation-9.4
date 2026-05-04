Input/Output Data
-----------------

The Input/Output data is the type of data an agent expects and delivers. For further information, see SAP JCo Uploader Agent UDRs

**Data Type**

**Description**

Input

The agent consumes UDRs of the `SAP_JCO` type: `HeaderUDR` and `RecordUDR`.

Output

By default, the agent does not produce any output. If the Enable Route Error Handling checkbox is selected, the output will be UDRs of type `RecordUDR`.

MIM
---

MIMtrue

### Publishes

**MIM Parameter**

**Description**

_Average Response Time (long)_

The average response time (in milliseconds) for each execution and commit.

_No of Executions (long)_

The total number of executions towards the SAP System.

### Accesses

The agent does not access any MIM resources.