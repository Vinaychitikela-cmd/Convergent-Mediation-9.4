The RecordHeader UDR is used to represent the headers associated with a Kafka message. Headers are key-value pairs that allow additional metadata to be attached to messages as they are produced or consumed.

The RecordHeader UDR can be populated via APL and used in the KafkaRecord which is routed to the Kafka Batch Forwarding Agent.

When consuming messages, the Kafka Batch Collection Agentreads the header information and populates a RecordHeader UDR in the KafkaRecord.

The following fields are included in the RecordHeader UDR:

**Field**

**Description**

`key (string)`

The name of the header; a string identifier for the metadata entry.

`value (bytearray)`

The value of the header; binary data associated with the key.