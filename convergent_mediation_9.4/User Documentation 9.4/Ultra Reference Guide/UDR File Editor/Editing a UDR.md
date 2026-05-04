Double-click a UDR in the **UDR File Editor** to open the **Edit UDR** dialog where you can edit the UDR.

**Column**

**Description**

Name

Displays the names of the UDR fields. A mandatory field can be edited by clicking the **Edit** button, but the **Present** checkbox cannot be cleared. An optional field can be edited, and the **Present** checkbox can be cleared. The value of a field can be cleared by clicking **Clear**. Note that removing a field containing sub-fields and then creating it again does not recreate the sub-fields. The same applies to elements in a list field.

The special field OriginalData holds the raw UDR input data which cannot be edited, only viewed by clicking the **View** button.

Value

Displays the field values. To edit a value, click **Edit** to open a dialog with the name of the field where you can change the value of the field.

Present

Shows whether the field is present in the **UDR View** or not.

Action

Contains the avilable Action buttons:

*   **Edit** - Opens a dialog with the name of the field where you can enter a different value.
    
*   **New** - Is available if you have cleared a field, and allows you to enter a new value in the Value field.
    
*   **Clear** - Clears the value in the Value field
    
*   **View** - Opens up the bytearray in the dialog OriginalData (bytearray) dialog
    

Show Only Present

Select this checkbox to only display present fields (as specified by the **Present** flag)