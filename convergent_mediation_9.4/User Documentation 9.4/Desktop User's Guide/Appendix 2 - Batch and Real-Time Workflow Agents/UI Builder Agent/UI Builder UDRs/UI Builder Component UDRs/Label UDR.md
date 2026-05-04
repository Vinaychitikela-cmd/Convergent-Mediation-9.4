The `Label UDR` is used to create a label that can be associated with a component.

Example APL code:

The following fields are included in the `Label UDR`:

**Field**

**Description**

attributes (map<string,string>)

This field may contain extra attributes to be added.

cssClasses (list<string>)

This field may contain a list of extra values added to class attribute. This is typically used to style the component. Please read more on [Bootstrap](https://getbootstrap.com/docs/5.3/helpers/color-background/).

id (string)

This field may contain the id of the component

labelFor (ComponentUDR)

This field may contain the component to associate the label with.