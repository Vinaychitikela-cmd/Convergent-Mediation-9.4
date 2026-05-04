You open the Data Masking processing agent configuration dialog from a workflow configuration. To open the Database collection agent configuration, click **Configuration** → **New Configuration**. Select **Workflow** from the **Configurations** dialog. When prompted to select workflow type, select **Batch**. Click **Add Agent** and select **Data Masking** from the **Processing** tab of the **Agent Selection** dialog.

The agent can be set to either mask or unmask data, and if you select to unmask data you can choose how you want to handle unmatching data; Ignore, Log a Warning in the System Log, or Route an Error to the selected agent. The mapping of UDR fields is done in the referenced Data Masking profiles. You have the option of referencing one or several Data Masking Profiles.

**Setting**

**Description**

Operation

Select if you want the agent to mask or unmask data by selecting the corresponding radio button.

On Unmatched Data

These settings are activated when you have selected to unmask data. If matching data is missing when unmasking data, you can select how you want the agent to handle that, either just ignore the data, log a warning to the System Log, or Route an error UDR on the selected route.

Data Masking Profiles

Add the Data Masking profiles you want the agent to use in this section. You can add several profiles.

UDR Types

Add the UDR types you want the agent to process in this field. If you only want to process the incoming UDR types, simply click on the **Set To Input** button.