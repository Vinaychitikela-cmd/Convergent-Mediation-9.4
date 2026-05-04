Kafka Access Control Lists (ACLs) are used to manage permissions for clients interacting with a Kafka cluster. When running Kafka batch transactions in MediationZone, different levels of access are required for Admin, Producer, and Consumer clients. This page outlines the minimal ACLs required for each client type, depending on your configuration and workflow.

The table below summarizes the typical minimal operations required for each client type when configuring Kafka ACLs for batch workflows. Use this as a quick reference when setting up or reviewing your Kafka permissions.

**Client Type**

**Required Operations (Minimal)**

**Resource Scope**

Admin

All (for auto topic creation) or Describe/List (manual)

All topics, groups, clusters

Producer

Write, Describe, DescribeConfigs, IdempotentWrite, Write (transactional-id)

Topics, cluster, transactional-id

Consumer

Read, Describe, DescribeConfigs, Read (group)

Topics, groups

note

**Note!**

*   Even when using only consumer agents, a batch workflow will always operate as both a producer and a consumer.
    
*   The required ACLs depend on whether you enable automatic topic creation or manage topics manually.
    
*   The ACL examples provided below have been confirmed to work in typical batch workflows (tested in automated and production environments). Your environment may require additional permissions depending on your specific use case and Kafka security policies.
    

**Note!**

*   Even when using only consumer agents, a batch workflow will always operate as both a producer and a consumer.
    
*   The required ACLs depend on whether you enable automatic topic creation or manage topics manually.
    
*   The ACL examples provided below have been confirmed to work in typical batch workflows (tested in automated and production environments). Your environment may require additional permissions depending on your specific use case and Kafka security policies.
    

Admin Client ACLs
-----------------

The Admin client is responsible for operations such as topic creation and configuration. The required permissions depend on your workflow setup:

### **Automatic Topic Creation**

If MZ/PE is configured to automatically create topics, the Admin client must have permissions to create, describe, and list all topics. For simplicity and to avoid permission issues, it is recommended to grant broad permissions to the Admin client.

**Example - Automatic Topic Creation Enabled**

\--command-config \--add --allow-principal "User:" --operation All --topic '\*' kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation All --group '\*' kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation All --cluster\]\]>note

**Note!**  
In most environments, the Admin user is left unrestricted to ensure all administrative operations succeed.

**Note!**  
In most environments, the Admin user is left unrestricted to ensure all administrative operations succeed.

### Manual Topic Creation

If topics are created manually, the Admin client only needs permissions to describe and list topics. This is a more restrictive setup and may be preferred in environments with strict security requirements.

Producer Client ACLs
--------------------

The Producer client requires permissions to write messages to topics and manage transactions. These permissions are essential for both standard and batch workflows.

**Example - Producer client, minimal set of ACLs**

\--command-config \--add --allow-principal "User:" --operation Write --operation Describe --operation DescribeConfigs --topic kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation IdempotentWrite --cluster kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation Write --transactional-id '\*'\]\]>

*   Write: Allows producing messages to the topic.
    
*   Describe/DescribeConfigs: Allows reading topic configuration.
    
*   IdempotentWrite: Required for transactional and idempotent message production (especially for batch workflows).
    
*   Transactional ID: Required for batch workflows using transactions.
    

These permissions have been confirmed to work in both automated tests and production environments.

Consumer Client ACLs
--------------------

The Consumer client requires permissions to read messages from topics and manage consumer groups. These permissions are necessary for all workflows that consume data from Kafka.

**Example - Consumer client, minimal set of ACLs**

\--command-config \--add --allow-principal "User:" --operation Read --operation Describe --operation DescribeConfigs --topic kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation Read --group '\*'\]\]>

*   Read: Allows consuming messages from the topic.
    
*   Describe/DescribeConfigs: Allows reading topic configuration.
    
*   Group Read: Allows joining and reading from consumer groups.
    

Special Considerations for Batch Workflows
------------------------------------------

Batch workflows always require both producer and consumer permissions, even if only a collection agent is used. The following internal topics are always used for batch transactions and must be accessible with the appropriate permissions:

*   wf\_txn
    
*   txn\_status
    

**Example - ACLs for** `txn_status` **and** `wf_txn` **topics**

\--command-config \--add --allow-principal "User:" --operation Read --operation Write --operation Describe --operation DescribeConfigs --topic wf\_txn kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation Read --operation Write --operation Describe --operation DescribeConfigs --topic txn\_status\]\]>note

**Note!**  
If you restrict the Admin user, ensure that the minimal required operations are permitted for your workflow. Otherwise, topic creation or configuration may fail.

**Note!**  
If you restrict the Admin user, ensure that the minimal required operations are permitted for your workflow. Otherwise, topic creation or configuration may fail.

**Example - Minimal ACLs for a Batch Agent**

The following commands provide a minimal set of ACLs for a batch agent user (replace <MZ/PE kafka\_user> and <topic\_name> as appropriate):

\--command-config \--add --allow-principal "User:" --operation Read --operation Write --operation Describe --operation DescribeConfigs --topic kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation Read --group '\*' kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation IdempotentWrite --cluster kafka-acls.sh --bootstrap-server \--command-config \--add --allow-principal "User:" --operation Write --transactional-id '\*'\]\]>