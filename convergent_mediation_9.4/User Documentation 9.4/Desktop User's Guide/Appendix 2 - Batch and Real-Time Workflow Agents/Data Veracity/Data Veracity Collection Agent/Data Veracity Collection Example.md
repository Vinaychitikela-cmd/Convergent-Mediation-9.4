This section contains one example for the Data Veracity collection agent.

Example Workflow:

**Example Data**

UDRs for the Data Veracity collection workflow can be created beforehand using the Data Veracity forwarding workflow found in Data Veracity Forwarding Example.

This is a workflow example for the Data Veracity Collection agent.

This workflow collects the UDRs from the Data Veracity table according to the selected Error Code as specified in Data Veracity profile.

The Data Veracity collection agent forwards UDRType(Dataveracity) to Analysis\_1 agent, and we cast the input.errorUDR to the Ultra that is expected by Encoder\_1 agent, and output to Disk.