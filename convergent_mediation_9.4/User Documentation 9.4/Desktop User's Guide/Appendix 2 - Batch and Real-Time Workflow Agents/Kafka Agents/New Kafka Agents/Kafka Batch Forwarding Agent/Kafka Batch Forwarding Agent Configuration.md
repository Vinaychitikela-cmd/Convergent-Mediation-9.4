You open the Kafka forwarding agent configuration dialog from a workflow configuration. Click  **Configuration** → **New Configuration.** Select **Workflow** from the **Configurations** dialog. When prompted to **Select workflow type**, select **Realtime.** Click **Add agent** and select **Kafka** from the **Processing** tab in the **Agent Selection** dialog.

_Kafka batch forwarding configuration._

There are no configuration settings for the Kafka batch forwarding agent. The agent must be preceded by an Analysis or Aggregation Agent that produces `KafkaRecord` UDRs.

note

**Note!**

You must configure a Kafka profile in the **Execution** tab in **Workflow Properties** for the workflow configuration to be valid.

**Note!**

You must configure a Kafka profile in the **Execution** tab in **Workflow Properties** for the workflow configuration to be valid.