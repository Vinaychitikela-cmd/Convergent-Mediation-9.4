The KafkaHeaderUDR is used to represent the headers associated with a Kafka message. Headers are key-value pairs that allow additional metadata to be attached to messages as they are produced or consumed.

The KafkaHeaderUDR can be populated via APL and used in Legacy KafkaUDR which is routed to the Legacy Kafka Producer.

When consuming messages, the Legacy Kafka Batch Collector reads the header information and populates a KafkaHeader UDR in the Legacy KafkaUDR.

The following fields are included in the KafkaHeaderUDR:

**Field**

**Description**

`key (string)`

The name of the header; a string identifier for the metadata entry.

`value (bytearray)`

The value of the header; binary data associated with the key.