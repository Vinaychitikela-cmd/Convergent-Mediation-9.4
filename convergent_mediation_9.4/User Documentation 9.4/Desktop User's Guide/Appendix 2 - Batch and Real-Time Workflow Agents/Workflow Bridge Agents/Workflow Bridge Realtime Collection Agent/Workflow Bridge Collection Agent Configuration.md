You open the **Workflow Bridge** collection agent configuration dialog from a workflow configuration. To open the **Workflow Bridge** processing agent configuration, click  **Configuration → New Configuration**. Select  **Workflow** from the Configurations dialog. When prompted to select a workflow type, select **Realtime**. Click **Add agent** and select **Workflow bridge** from the Collection tab of the Agent Selection dialog.

**Setting**

**Description**

Profile

This is the profile to use for communication between the workflows. For information about how to configure a Workflow Bridge profile, see Workflow Bridge Profile.

All workflows in the same workflow configuration can use separate profiles. For this to work, the profile must be set to Default in the Workflow Table tab found in the Workflow Properties dialog. For further information on the Workflow Table tab, refer to Workflow Table.

To select a profile, click on the **Browse...** button, select the profile to use, and then click **OK** .

Port

This is the default port that the collecting server will listen to for incoming requests. A valid port value is between 1 and 65535.

If you have a collecting workflow with several instances, you have to open the Workflow Properties, and set the WFB Collector - Port field to Default. Then you can enter the different ports you want to use for the different instances in the workflow instance table, as each instance need to listen to a separate port.

note

**Note!**  
If both the collection and forwarding workflows are executing on the same execution context, an ephemeral port will be used regardless of the value set in this field.

**Note!**  
If both the collection and forwarding workflows are executing on the same execution context, an ephemeral port will be used regardless of the value set in this field.

Stream ID

Workflow Bridge collection and forwarding agents use Stream IDs to manage connections between multiple workflow instances. Instead of creating separate profiles for each pair of workflows, you can use a single profile and assign a **Stream ID** to ensure that the correct workflows are linked. This is particularly useful when scaling your system, as it allows new workflow instances to automatically find their corresponding counterparts.

**Example – Configuring a Stream ID in Workflow Bridge Collection and Forwarding Agents**

You need to scale your system by adding multiple instances of connected workflows. Instead of manually configuring separate Workflow Bridge profiles for each instance, you can use Stream IDs to automatically pair workflows.

For example, if three processing workflows (A, B, and C) need to send data to three corresponding collection workflows (X, Y, and Z), you can define stream IDs like "A-X", "B-Y", and "C-Z". This ensures each processing workflow sends data to the correct collection workflow while maintaining a simpler, more scalable configuration.