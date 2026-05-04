The `Form UDR` is used to create a form that includes other components where you can enter data to be sent to workflow.

Example of a simple form with one TextField and one Button

You can use the following APL code to create a form as shown above:

Another example of a form that uses a grid to place the components.

Example of a form using grid

The APL code to produce the above example is this:

Example of APL code 0){ col.width = width; } col.components = listCreate(ComponentUDR, comp); return col; } GridRow getRow(list columns){ GridRow row = udrCreate(GridRow); row.columns = listCreate(GridColumn); for (GridColumn column: columns) { listAdd(row.columns, column); } return row; }\]\]>

The following fields are included in the `Form UDR`:

**Field**

**Description**

action (string)

This field may contain a string that specifies where to send the form data when a form is submitted.  
Possible values:

*   An absolute URL - points to another web site (like "[http://www.example.com/example.htm](http://www.example.com/example.htm)")
    
*   A relative URL - points to a url within the web site (like "example")
    

attributes (map<string,string>)

This field may contain extra attributes to be added.

components (list<ComponentUDR>)

This field may contain a list of child components, the components that will produce the form data. They can be added direct in the list or inside a Grid UDR and then the Grid UDR is added here.

cssClasses (list<string>)

This field may contain a list of extra values added to class attribute. This is typically used to style the component. Please read more on [Bootstrap](https://getbootstrap.com/docs/5.3/helpers/color-background/).

encoding (string)

This field may contain may a string for encoding. Some constants is added to help:  
`URL_ENCODED`, `TEXT_PLAIN`, `MULTIPART`  
**Default is URL\_ENCODED.**

id (string)

This field may contain the id of the component

method (int)

This field may contain method used to submit the form. Possible values are:  
`METHOD_GET`, `METHOD_POST`.  
**Default is METHOD\_GET.**

name (string)

This field may contain the name of the component