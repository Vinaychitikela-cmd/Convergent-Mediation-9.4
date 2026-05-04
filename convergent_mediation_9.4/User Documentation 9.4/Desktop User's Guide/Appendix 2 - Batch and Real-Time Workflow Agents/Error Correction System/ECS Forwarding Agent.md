Error UDRs are forwarded to ECS using the **ECS Forwarding** agent in a batch workflow. It is recommended to precede this with an **Analysis** or **Aggregation** agent to associate an error code and message (the value for Error Case column in ECS Inspector) to the UDR using the [udrAddError()](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352150127/UDR+Functions#udrAddError) APL function.

For structured error tracking, the ECS Forwarding agent also allows MIM values to be associated with the error UDR before transmission to ECS.

note

**Note!**

ECS Forwarding agent is designed specifically for error UDR data. Error batch data handling is performed separately through the cancelBatch functionality.

**Note!**

ECS Forwarding agent is designed specifically for error UDR data. Error batch data handling is performed separately through the cancelBatch functionality.

note

**Note!**

Aggregation and Duplicate UDR agents have an in-built mechanism to send error UDRs to ECS by routing the UDRs directly to the ECS Forwarding agent when certain error conditions are detected. The system includes two predefined error codes, `AGGR_UNMATCHED_UDR` and `DUPLICATE_UDR,` corresponding to the agents for these specific error conditions.

For more information, see [Aggregation Agent](https://infozone.atlassian.net/wiki/x/3r78F) and [Duplicate UDR Agent](https://infozone.atlassian.net/wiki/x/RcX8F).

**Note!**

Aggregation and Duplicate UDR agents have an in-built mechanism to send error UDRs to ECS by routing the UDRs directly to the ECS Forwarding agent when certain error conditions are detected. The system includes two predefined error codes, `AGGR_UNMATCHED_UDR` and `DUPLICATE_UDR,` corresponding to the agents for these specific error conditions.

For more information, see [Aggregation Agent](https://infozone.atlassian.net/wiki/x/3r78F) and [Duplicate UDR Agent](https://infozone.atlassian.net/wiki/x/RcX8F).

* * *

falsetruefalsetruetruetruetruefalse

This section has the following subsections: