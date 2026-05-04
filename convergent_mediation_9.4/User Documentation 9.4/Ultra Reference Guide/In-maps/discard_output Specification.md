Sometimes it is necessary to describe parts of the external format as an `in_map`, despite the lack of interest in processing the decoded data. That is, when there are more complex types of filler data and this information is to be discarded.

**Example - discard\_output specification**

This example produces `DataTarget` UDRs and discards any filler (assuming that the referred formats are properly defined).