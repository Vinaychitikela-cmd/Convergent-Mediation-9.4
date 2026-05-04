The SQL forwarding agent encapsulates erroneous UDR along with the error message that describes the error, in a new UDR. This enables you to process the faulty UDR, adjust the processing according to the error type, and prevent the workflow from aborting due to selected error types.

Example - **Handling erroneous UDRs in a batch workflow**
---------------------------------------------------------

Consider the following workflow:

The SQL forwarding agent identifies the `asciiSEQ_TI` UDR as erroneous, and creates an `errorUDR` that wraps together the original UDR with the error message that was generated:

The erroneous UDR before and after SQL forwarding:

If you have selected the option **Upon Exception,** route the entire executed batch instead of a single UDR; an `errorUDRList` UDR is routed instead.