You can change the state of a selected number of entries, or if no entries are chosen, all entries. The possible states are “New” or “Reprocessed**”**:

**State**

**Description**

New

Indicates that the entry is ready for processing.

Reprocessed

Indicates that the entry has been collected by an ECS agent and reprocessed with errors.

Processed data can be reset to “New” to enable recollection.

note

**I**f the number of matches exceeds the maximum number of UDRs that can be displayed (see Maximum Number of Displayed UDR Entries), the state change will still be applied to all matching entries.

**I**f the number of matches exceeds the maximum number of UDRs that can be displayed (see [Maximum Number of Displayed UDR Entries](/wiki/spaces/MD94/pages/352077266/ECS+Inspector+Table#Maximum-Number-of-Displayed-UDR-Entries)), the state change will still be applied to all matching entries.

Changing State of Selected or All Entries
-----------------------------------------

To change state of selected or all entries:

1.  Select the entries you want to change in the table, or click the **Select All** button to apply changes to all matching entries. Then right-click and select **Set State...** 
    
2.  The **Set State** dialog opens, displaying the total number of entries that will be affected.
    

note

**Note!**

If the number of matching entries exceeds the maximum number of entries that can be displayed in the ECS Inspector, the dialog will indicate that all matching entries will be affected. If you proceed, another dialog will open, providing information about the total number of entries that will be affected and asking if you want to continue.

**Note!**

If the number of matching entries exceeds the maximum number of entries that can be displayed in the ECS Inspector, the dialog will indicate that all matching entries will be affected. If you proceed, another dialog will open, providing information about the total number of entries that will be affected and asking if you want to continue.

2.  Select the state **New** or **Reprocessed** and click **OK**. If the number of matching entries exceeds the maximum number of entries that can be displayed, you will be asked if you want to continue.
    
3.  Click **Yes** to continue.
    

note

**Note!**

If the number of matching entries exceeds the maximum number of entries that can be displayed, a progress bar will show the progress of the state change. This can be useful when changing the state for a large number of entries.

Otherwise, the state simply changes in the table, and the timestamp in the **Last RP State Change** column is updated (see ECS Inspector Table Columns).

**Note!**

If the number of matching entries exceeds the maximum number of entries that can be displayed, a progress bar will show the progress of the state change. This can be useful when changing the state for a large number of entries.

Otherwise, the state simply changes in the table, and the timestamp in the **Last RP State Change** column is updated (see [ECS Inspector Table Columns](/wiki/spaces/MD94/pages/530972911/ECS+Inspector+Table+Columns)).