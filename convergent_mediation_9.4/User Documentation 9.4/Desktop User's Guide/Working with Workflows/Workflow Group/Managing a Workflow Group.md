This page explains how to manage your workflow groups.

22falsedisclisttrue

Opening a Workflow Group Configuration
--------------------------------------

You create a new workflow group configuration from the Configuration view of the Desktop User Interface. To open the workflow group configuration, click **Configuration** → **New Configuration**. Select **Workflow Group** from the **Configurations** dialog.

To open an existing workflow group configuration, click **Configuration** and select the workflow group configuration in the Configuration Browser, or right-click a workflow configuration and then select **View Configuration**.

Creating a Workflow Group
-------------------------

You create a workflow group by adding a workflow or a workflow group as a member to the group.

To create a workflow group:

1.  In the **Available To Add** pane, select a workflow or a workflow group.
    

notee19ea177-3c07-4395-bd0a-1835623861c2

**Note!**

An invalid workflow member will not affect the validity of the workflow group.

**Note!**

An invalid workflow member will not affect the validity of the workflow group.

2.    Click the button. The member is added in the **Group Members** list.
    

note6708504e-840e-4cdd-9e3e-b185327bc87f

**Note!**

Batch, task and system task workflow members can be combined in a workflow group, but real-time workflow members can only be combined with other real-time workflow members. However, for real-time workflows, we recommend that only one workflow is included in each workflow group, unless you have selected the **Continuous Workflow Execution** checkbox in the **Execution** tab, which will allow you to have multiple real-time workflows in the same group.

**Note!**

Batch, task and system task workflow members can be combined in a workflow group, but real-time workflow members can only be combined with other real-time workflow members. However, for real-time workflows, we recommend that only one workflow is included in each workflow group, unless you have selected the **Continuous Workflow Execution** checkbox in the **Execution** tab, which will allow you to have multiple real-time workflows in the same group.

3.    Click the **Save As** button and give the new workflow group a name.
    

Removing a Member from a Workflow Group
---------------------------------------

When you remove a member from a workflow group, the member does not cease to exist:

*   A workflow member may still be running according to its configuration, or as a member of a workflow group in the system.
    
*   A workflow group member may still run as a member of another workflow group in the system.
    

  To remove a member from a workflow group:

1.  Select the member that you want to remove in the **Group Members** list in the **Members** tab in workflow group configuration. 
    
2.  Click the **Remove** button. You will get a question if you are sure you want to remove the member.
    
3.  Click **Yes** if you are sure. The member is removed from the group.
    

Executing a Workflow Group
--------------------------

Execute the Workflow group either manually, from the Execution Manager - see Execution Manager or, schedule an automatic execution - see the section below, Scheduling.

Configuring a Workflow Group
----------------------------

Configuring a workflow group includes:

*   Planning members' execution order
    
*   Setting the workflow group execution parameters
    
*   Setting the workflow group scheduling parameters 
    

### Members' Execution Order

When planning the execution order of the members in your workflow group, use the Prerequisites column in the Group Members table. By doing so you ensure:

*   A linear execution
    
*   A certain execution order
    
*   That every member is fully executed before the next member starts running
    

**Hint!**

If you use the **Continuous Workflow Execution** setting, you can override this behavior by allowing scheduled workflows to execute even though not all workflow members are finished. See the section below, Execution, for further information. 

To configure members' execution order:

1.  Select a member in the **Group Members** pane in the **Members** tab.
    
2.  Click the **Edit** button. The **Prerequisites** dialog box opens.
    
    _The Prerequisites dialog box_
    
3.  Select the checkboxes for the members that the current member should follow.
    
4.  Click **OK**. See the image below for an example of how it may look.
    
    _Workflow Group member’s execution prerequisites_
    
    You can rearrange the members' order of appearance in the **Group Members** list, by using the **Up** and **Down** buttons. When rearranging a list, that is already configured with Prerequisites you notice that the **Prerequisites** parameter is removed and a yellow warning icon appears instead. Note that this does not affect the workflow group validity. To remove the notification sign, either open the **Prerequisites** dialog box and click **OK**, or - to remove all the notification signs - save the workflow group configuration, and reopen it.
    

Execution
---------

Click the **Execution** tab in the workflow group configuration.

_The Workflow Group Execution tab_

**Entry**

**Description**

Max Simultaneous Running Workflows

Enter the maximum number of workflows you want to be able to run concurrently.

notec2f2d110-c8aa-4123-a2ab-1aa9013c2a82

**Note!**

If you do not specify a limit, your specific work environment and equipment will determine the maximum number of workflows that can run simultaneously. This value applies only to the workflow group that you are defining and does not affect members that are workflow groups.

**Note!**

If you do not specify a limit, your specific work environment and equipment will determine the maximum number of workflows that can run simultaneously. This value applies only to the workflow group that you are defining and does not affect members that are workflow groups.

Startup Delay

If **Max Simultaneous Running Workflows** is set to a value larger than 1, enter the delay (in seconds) of the execution start for each of the workflows that may run simultaneously.

note8c7c10d1-4d10-45bc-a56f-c1b1acb45881

**Note!**

*   If you do not enter any value, a very short delay will be applied by the system, by default.
    
*   You can assign a Startup Delay regardless of the members' status. Once the delay is up, if the member in turn is disabled, the Workflow group attempts to execute the next member.
    

**Note!**

*   If you do not enter any value, a very short delay will be applied by the system, by default.
    
*   You can assign a Startup Delay regardless of the members' status. Once the delay is up, if the member in turn is disabled, the Workflow group attempts to execute the next member.
    

Continuous Workflow Execution

Select this checkbox if you want to allow members in scheduled workflow groups to execute on schedule even though all workflow members in the group have not finished execution.

This may be useful in case one member is delayed for some reason. In that case remaining workflow members will not be prevented from executing on schedule. 

note57e148bb-d1f4-4bb8-8c7e-41001f676b08**Note!**

This feature is not supported for nested group members, only workflow members.

For a workflow group with a member that is delayed over the next scheduled time, this setting makes the member execute immediately when it is finished, and the group will be in a continuous Running state, not switching to Idle in between executions as is the default behavior.

This needs to be considered when making configurations based on workflow group states.  **Note!**

This feature is not supported for nested group members, only workflow members.

For a workflow group with a member that is delayed over the next scheduled time, this setting makes the member execute immediately when it is finished, and the group will be in a continuous Running state, not switching to Idle in between executions as is the default behavior.

This needs to be considered when making configurations based on workflow group states.  

Continue

This option activates the default behavior on member abort, which means that the workflow group will run until all its members are fully executed and/or all are aborted.

note3c019401-8d1f-479d-9cee-036b3d1bb891

**Note!**

This means that groups with real-time workflow members continue to run until all the members are aborted or stopped manually.

**Note!**

This means that groups with real-time workflow members continue to run until all the members are aborted or stopped manually.

Stop

Select this option to have the workflow group stop when a member aborts. A batch Workflow will finish the current batch and then stop.

Stop Immediately

Select this option to have the workflow group stop immediately when a member aborts. A batch workflow will stop even in the middle of processing a batch.

Enable

Select this checkbox to enable the workflow group execution settings.

note6f0b91ef-7be9-4efc-aab2-93cdda3f3a8b

**Note!**

*   Execution settings that you configure here, only apply to workflow members for which execution settings have not been enabled in the configurations that they are part of.
    
*   Workflow groups cannot run as stand-alones, and will be executed on the Platform.
    

**Note!**

*   Execution settings that you configure here, only apply to workflow members for which execution settings have not been enabled in the configurations that they are part of.
    
*   Workflow groups cannot run as stand-alones, and will be executed on the Platform.
    

Distribution

A workflow executes on an EC. You can specify which EC Groups to use, or the system can select them automatically.

The **Distribution rules** are applied to all included workflow group members, such as workflows and workflow group configurations. When there are conflicting settings, the members that are lowest in the workflow group hierarchy have precedence.

When the **Distribution rules** of the workflow group configurations are set on the same level in the hierarchy, they do not conflict with each other.

notee0f475e3-8368-41fb-9761-ca549aa05655

**Note!**

If you configure the distribution using EC Groups, the selected distribution type is also applied to the ECs within those groups.

**Note!**

If you configure the distribution using EC Groups, the selected distribution type is also applied to the ECs within those groups.

noted6ba3752-0fd8-47b4-9d9d-2fecbbe98f5f

**Note!**

The scheduling logic for selecting an EC to run the workflow occurs in two phases:

1.  The system selects all available ECs that match any of the groups specified in the configuration and are not marked for shutdown.
    
2.  From the filtered list, the system selects an EC to start the workflow based on the specified distribution type.
    

**Note!**

The scheduling logic for selecting an EC to run the workflow occurs in two phases:

1.  The system selects all available ECs that match any of the groups specified in the configuration and are not marked for shutdown.
    
2.  From the filtered list, the system selects an EC to start the workflow based on the specified distribution type.
    

The following options exist:

**Sequential** - The scheduler selects the first available EC from the list of EC Groups, checking each group in order. If no EC is available in the first group, it proceeds to the next group, and so on. Within a group, the order in which ECs are checked is undefined but typically consistent between runs.

**Workflow Count** - The workflow starts on the EC with the fewest running workflows. Only ECs within the specified EC Groups are considered if the EC Groups list contains at least one entry.

**Machine Load** - The workflow starts on the EC with the lowest machine load. Only ECs within the specified EC Groups are considered if the EC Groups list contains at least one entry. Selection is based on information from the System Statistics sub-system.

**Round Robin** - The scheduler distributes workflows across the available ECs in a round robin fashion. All matching ECs from the specified EC Groups are included in the rotation. ECs in the rotation are in an undefined order, and if an EC is unavailable, the workflow is started on the next available EC in the sequence.

Scheduling
----------

The cause of execution for a workflow group can either be a planned time scheme or a specific event. You can configure the cause of execution in the **Scheduling** tab.

note7ca8841a-8a9f-4efc-80c2-98cc55dacb72

**Note!**

Changes to a running workflow group will not apply until the group has finished running, which means that a real-time workflow will have to be stopped manually for changes to apply.

**Note!**

Changes to a running workflow group will not apply until the group has finished running, which means that a real-time workflow will have to be stopped manually for changes to apply.

note5862c9c2-197d-4bd7-b77c-f3bc5d9627fa

**Note!**

All times shown in the **Scheduling** section are based on the time zone of the server hosting the MediationZone Platform (platform time). Other parts of the user interface may be shown in the desktop’s local time zone. This means that the same schedule can appear as different clock times on other machines.

For example, if the platform server runs in UTC and your desktop is UTC+2, a schedule starting at 08:00 in **Scheduling** will appear as 10:00 in the **Detail Views** tab of **Execution Manager**, that adjust to your local time.

**Note!**

All times shown in the **Scheduling** section are based on the time zone of the server hosting the MediationZone Platform (platform time). Other parts of the user interface may be shown in the desktop’s local time zone. This means that the same schedule can appear as different clock times on other machines.

For example, if the platform server runs in UTC and your desktop is UTC+2, a schedule starting at 08:00 in **Scheduling** will appear as 10:00 in the **Detail Views** tab of **Execution Manager**, that adjust to your local time.

_The Workflow Group Scheduling tab_

**Entry**

**Description**

Day Plans

Use this table to plan timed triggers that will execute your Workflow group. Note that you can define a list of various plans. The system picks the plan that meets the top priority according to the section below, Day Plans Priority Rule.

Event Trigger

Use this table to define an event execution trigger for the Workflow group, see the section below, Event Triggers.

Day Plans Priority Rule
-----------------------

The Day Plans table lets you create a list of different execution schemes of the Workflow group. You configure each Day Plan to any interval between executions.

note50f12b0d-8b5a-48dd-a556-117fe691a52c

**Note!**

Two Day Plans should not contradict each another. An example of an invalid configuration: Day Plan A is set to Tuesdays Off, while Day Plan B is set to Every 5 minutes between 15:00:00 and 15:05:00 on Tuesdays.

**Note!**

Two Day Plans should not contradict each another. An example of an invalid configuration: Day Plan A is set to Tuesdays Off, while Day Plan B is set to Every 5 minutes between 15:00:00 and 15:05:00 on Tuesdays.

The system applies the following priority rule for picking a Day Plan out of the list:

1.    Last day of month
    
2.    Day of month (1-31)
    
3.    Weekday (Monday-Sunday)
    
4.    Every day
    

  To Configure a Day Plan Schedule:

  Click the **Add** button below the **Day Plan** table in the **Scheduling** tab. The **Add Day Plan** dialog opens.

_The Add Day Plan dialog_

**Entry**

**Description**

Day

Select the target day. Valid options are:

*   **Every day**
    
*   **A specific weekday**
    
*   **A specific day of the month (1-31)**
    
*   **The last day of the month**
    

Day Off

Select this checkbox to avoid execution on the day specified in the Day list.

Start At

Enter a start time for the first execution.

Stop At

Enter the time for when execution should stop.

note126b7897-e82a-45d6-9042-5343b50e1e03

**Note!**

If these fields are left empty, the default stop time, which is 23:59, is applied.

**Note!**

If these fields are left empty, the default stop time, which is 23:59, is applied.

Repeat Every

Enter the interval between execution start time in seconds, minutes, or hours.

note2ebdd5cd-ba39-4232-a218-b29359251297

**Note!**

If this field is left empty, only one execution session is run at the specified start time.

**Note!**

If this field is left empty, only one execution session is run at the specified start time.

note5690ec75-a363-4548-bf9d-e3873f685288**Note!**

If a member in a group is delayed for some reason, and not finished at the time the execution is set to be repeated, all members in the group have to wait until the next repeat time. To override this behavior, you can use the **Continuous Workflow Execution** setting in the **Execution** tab. See the Execution section above. **Note!**

If a member in a group is delayed for some reason, and not finished at the time the execution is set to be repeated, all members in the group have to wait until the next repeat time. To override this behavior, you can use the **Continuous Workflow Execution** setting in the **Execution** tab. See the Execution section above. 

Event Triggers
--------------

To trigger the execution of a Workflow group you add a row to the **Event Trigger** table. A row can be either a certain event, or a chain of events, that must occur in order for the Workflow group execution to set off.

noted5e96c33-f400-4f2c-a3aa-a226681941f2

**Note!**

An Event Trigger that is comprised of a chain of events will take effect only when all the events that it includes have occurred.

The events that have occurred are stored in memory. When MediationZone is restarted this information is lost and none of the events on the event chain are considered to have occurred.

**Note!**

An Event Trigger that is comprised of a chain of events will take effect only when all the events that it includes have occurred.

The events that have occurred are stored in memory. When MediationZone is restarted this information is lost and none of the events on the event chain are considered to have occurred.

To Configure an Event Trigger:

1.  Click the **Add** button beneath the **Event Triggers** table. The **Add Event Chain Trigger** dialog opens.
    
    _The Add Event Chain Trigger Dialog_
    
2.  Click the **Add** button. The **Add Event Selection** dialog opens.
    
    _The Add Event Selection dialog_
    
3.  Select an **Event Type** from the drop-down list. See Event Fields in Event Notifications Configuration.
    
4.  Double-click an entry in the Event Filter table. The Edit Match Value dialog opens.
    
5.  Click the **Add** button. The **Add Match Value** dialog opens.
    
6.  If you want to filter all the events based on specific values of the selected type, enter the values in the **Match Value(s)** column. Otherwise, if you leave the default value, all events of the selected event type will trigger the execution of the Workflow group.
    
7.  Click **Add/OK/Close** to close each of the four dialog boxes, confirming that your entry is included.
    

noteed732041-816c-4a7b-b69d-94a7e20bba53**Note!**

There are no referential constraints for Event Triggers nor any way to track relations between workflows that are triggered by one another. For example: Workflow A is defined to be activated when Workflow B is activated. Workflow B may be deleted without any warnings, leaving Workflow A, still a valid workflow, without a trigger. This can happen since value matching is based on a regular expression of the workflow name, and not on a precise link match. **Note!**

There are no referential constraints for Event Triggers nor any way to track relations between workflows that are triggered by one another. For example: Workflow A is defined to be activated when Workflow B is activated. Workflow B may be deleted without any warnings, leaving Workflow A, still a valid workflow, without a trigger. This can happen since value matching is based on a regular expression of the workflow name, and not on a precise link match.