To open the Kafka real-time forwarding agent: Click **Configuration** → **New Configuration.** Select **Workflow** from the **Configurations** dialog. When prompted to select a workflow type, select **“Batch”.** Click **Add agent** and select **Kafka** from the **Processing** tab in the **Agent Selection** dialog.

Unlike the other Kafka agents, you do not need to configure the Kafka profile in the Workflow properties for the real-time forwarding agent. Instead, you configure it directly in the agent’s configuration.

_Kafka real-time forwarding agent configuration_

**Configuration setting**

**Descrtiption**

Kafka Profile

The Kafka profile that is to be linked to the agent.

There are no other configuration settings for the Kafka real-time forwarding agent. The agent must be preceded by an Analysis or Aggregation Agent that produces `KafkaRecord` UDRs.