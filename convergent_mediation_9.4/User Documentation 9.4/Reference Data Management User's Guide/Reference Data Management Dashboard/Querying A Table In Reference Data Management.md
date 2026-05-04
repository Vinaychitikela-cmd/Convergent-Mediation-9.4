To query a table, you can do the following:

*   click the **Get Started** button from the initial dashboard page
    
*   click the **Query** button on the result view. A **Query** dialog will open where you will configure the criteria for your query.
    

note

**Note!**

If a query was done previously, last applied query settings will be reloaded. If it is unable to fully reload, a notification will prompt users to verify and update the values accordingly.

Opening the **Query** dialog will discard any uncommitted changes and refresh the Reference Data Profiles if there are any changes to the profiles.

**Note!**

If a query was done previously, last applied query settings will be reloaded. If it is unable to fully reload, a notification will prompt users to verify and update the values accordingly.

Opening the **Query** dialog will discard any uncommitted changes and refresh the Reference Data Profiles if there are any changes to the profiles.

_Full **Query** dialog with **Query Options** and **Query Expressions**_

**Setting**

**Description**

Saved filters

Allows you to manage saved filters within the Query dialog.

*   **Update** - Allows you to modify existing saved filter by updating the options.  
    To update, select the desired filter, edit the options and click **Update** from the **Acrion**  
    Select the desired filter, edit the options, click Action > Update to update the saved filter.
    
*   **Delete** - Allows you to delete saved filter. Select desired filter, click Action > Delete to delete the saved filter.
    
*   **Save New** - You are only able to save new filter once you have selected a profile and a table. Upon saving, the filter will be added to the list of saved filters for future use.
    

Action

Contains the following actions to manage the saved filters:

*   **Update** - Allows you to modify existing saved filter by updating the options.  
    To update, select the desired filter, edit the options and click **Update** from the **Action** dropdown.
    
*   **Delete** - Allows you to delete saved filter.  
    To delete, select the desired filter, click **Delete** from the **Action** dropdown.
    
*   **Save New** - You are only able to save new filter once you have selected a profile and a table. Upon saving, the filter will be added to the list of saved filters for future use.
    

Reference Data Profile

Allows you to select a Reference Data Profile that contains the table you want to query from. For more on Reference Data profiles, you can refer to Reference Data Profile .

Search Type

There are two types of search that you can select as follows:

*   **Standard** - Query the results from a table based on the Reference Data Management profiles in the system. This query supports the following operations on query result:
    
    *   Insert Row
        
    *   Edit
        
    *   Delete
        
    *   Export
        
    *   Import
        
*   **Join Table** - Query the results from join tables based on the Reference Data Management profiles in the system, supports following operations on query result:
    
    *   Export
        

Table

This option appears once you have selected a profile and **Standard Search Type**. This is a dropdown list of tables configured in the selected Reference Data profile. You select from one table in the list to perform your query on.

Main Table

This option appears once you have selected a profile and **Join Table Search Type**. This is a dropdown list of tables configured in the selected Reference Data profile. You select from one table in the list to perform your query on. The alias of the selected main table will always be **t1** which will be used for Join Constraints.

Join Conditions

This option appears once you have selected a profile and **Join Table Search Type**. Add join conditions to combine two or more tables by selecting Table Name, Join Type and configure Join Constraints. The alias of the selected table will be stated next to the Table Name label, for e.g: The screenshot below indicates that **t2** will be the alias of the table.

The following join types are supported:

*   JOIN
    
*   INNER JOIN
    
*   LEFT JOIN
    
*   RIGHT JOIN
    
*   CROSS JOIN
    

_Reference Data Management - Join Condition Dialog_

_Join Constraint_ is used to specify the conditions for joining tables, for e.g: _**t1.column\_id=t2.column\_id.**_

Show Columns

This option appears once you have selected a profile and a table. This displays all the column names available in the selected table. You can remove and add the columns at your choosing to be displayed in the query result. Clicking on the **All** button will select all the columns in the table.

All columns are selected by default.

Data Set Size

This option appears once you have selected a profile and a table. The value in this field controls the maximum row count per data set. The queried data is fetched from the Platform in data sets of configurable size. A large size typically results in a faster query but it may take longer to display the first data set.

note

**Note!**

Data set is the scope in which query results are displayed and modifications are applied. When switching data set, any uncommitted changes will be discarded.

Users switch between data sets with buttons on the footer bar in the query result view.

**Note!**

Data set is the scope in which query results are displayed and modifications are applied. When switching data set, any uncommitted changes will be discarded.

Users switch between data sets with buttons on the footer bar in the query result view.

Query Expressions

This option appears once you have selected a profile and a table. **Query Expressions** allow you to filter the query results according to the criteria you configure in this option. Click on **New Expression** to add one to the query.

Sort Expression

This option appears once you have selected a profile and a table, defaulted to first column in ascending direction. **Sort Expressions** allow you to sort the query results according to the criteria you configure in this option. Click on **New Sort Expression** to add additional expression.

Query Expressions
=================

_**Query Expressions** configuration in the **Query** dialog_

**Setting**

**Description**

Column

This is a column in the selected database table.

note

**Note!**

Only columns with supported data types are available for selection.

**Note!**

Only columns with supported data types are available for selection.

Operator

This is a comparison operator that is applied to the values in the specified column and the value.

The available operators are:

*   equals
    
*   not equals
    
*   like
    
*   not like
    
*   greater than
    
*   greater than or equals
    
*   lesser than
    
*   lesser than or equals
    
*   between
    

Value

This field contains a value that is used in the expression. When **between** is the selected operator, two value fields are displayed.

You can use SQL wildcards such % and \_ with the operators like and not like.

An underscore (\_) in the pattern matches exactly one character (as opposed to one byte in a multibyte character set) in the value.

A percent sign (%) in the pattern can match zero or more characters (as opposed to bytes in a multibyte character set) in the value. The pattern '%' cannot match a null.

Sort Expressions
================

_Sort Expressions configuration in the Query dialog_

**Setting**

**Description**

Column

This is a column in the selected database table which data needs to be sorted.

note

**Note!**

Only columns with supported data types are available for selection.

**Note!**

Only columns with supported data types are available for selection.

Direction

You can select to view the query results in the following manner:

*   Ascending - Query result is sorted from lowest to highest value
    
*   Descending - Query result is sorted from highest to lowest value
    

Querying a Result
=================

To query a result:

1.  On the **Query** dialog, choose a Reference Data Profile by clicking on the **Browse** button. Look for and select the profile that has the tables you want to search from using the **Select Reference Data Profile** dialog.  
    
    _Reference Data Profile selection dialog_
    
2.  Select a **Search Type** and a table from the **Table** dropdown list. The tables configured in the Reference Data Profile will appear here.  
    
    _Selecting a table from the Query dialog_
    
3.  Select the columns to include or view in the query results and configure the maximum data set value should you require it to be set to a different number.
    
    _Selecting columns_
    
4.  You can also add query expressions to refine the result of the query by filtering out certain data. If you did not configure any expressions, the entire table will be retrieved and up to the number set in **Data Set Size** will be displayed at a time in the query result view.
    
5.  Add sort expressions to specify sort criteria for retrieving data in ascending or descending order.
    
    _Selecting Sort Expression column_
    
6.  Click on **Apply** and the result will be shown in a view. The status bar at the top and the footer bar displays information about the current query configuration. Click on the status bar to reveal the list of configured query expressions if any. From this view, you can then query again, filter with the **Search Bar**, switch to another data set, insert a new row, edit the fields in the view, delete rows, refresh the view, export the data set, export the entire table or import from data from a CSV file.
    

note

**Note!**

Drag and drop columns to change the order of the columns. The result of **Export** action will match the order of the columns.

Column sorting is allowed one column at a time. String and number sorting is supported and uncommitted inserted rows are excluded.

**Note!**

Drag and drop columns to change the order of the columns. The result of **Export** action will match the order of the columns.

Column sorting is allowed one column at a time. String and number sorting is supported and uncommitted inserted rows are excluded.

_An example of the query result view._

JSON Viewer
===========

The JSON Viewer is available to assist you by displaying JSON data in a more readable form. This is only available for columns that contain valid JSON format.

Follow the steps below to view the JSON data.

1.  In the **Query Result View**, click the **View Value** button.
    
2.  If the column contains a valid JSON format, the **Viewing Value** dialog contains the following tabs:
    
    *   Grid - Displays the JSON data in a grid form.
        
    *   Text - Displays the JSON data in a text form.
        
3.  For columns that do not contain valid JSON format, the **Viewing Value** dialog will display the **Text** tab only.
    
    _Viewing Value - Text tab (for invalid JSON data)_