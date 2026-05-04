The Icon UDR is used to create a Font Awesome icon. The icon name must match one from the [Font Awesome](https://fontawesome.com/) library, which requires an internet connection.

Alternatively, you can use the [Line Awesome](https://icons8.com/line-awesome) library, which is bundled in MediationZone and does not require internet access. To use Line Awesome, set the `lineAwesome` property to `true` and use the corresponding Line Awesome icon names, for example, `la-ban` instead of `fa-ban`.

You can also stack two icons. The icon specified in the `stackedIconName` field will appear on top and be slightly larger than the one below.

A stacked icon

To create the stacked icon shown above, enter the following code:

The following fields are included in the `Icon UDR`:

**Field**

**Description**

attributes (map<string,string>)

This field may contain extra attributes to be added.

cssClasses (list<string>)

This field may contain a list of extra values added to class attribute. This is typically used to style the component. Please read more on [Bootstrap](https://getbootstrap.com/docs/5.3/helpers/color-background/).

iconColor (string)

This field may contain a string of the color. It will be added in the style attribute. It must follow CSS Color style.

iconName (string)

This field must contain the icon name. It must be a Font Awesome icon name, eg. fa-magnifying-glass.

iconStyle (string)

This field may contain a string of the icon style. It must following Font Awesome.  
Some constants is added to help:  
`SOLID`, `REGULAR`, `LIGHT`, `DUETONE` and `THIN`  
**Default is SOLID**

id (string)

This field may contain the id of the component.

stackedIconColor (string)

This field may contain a string of the color for the stacked icon. It will be added in the style attribute. It must follow CSS Color style.

stackedIconName (string)

This field may contain the icon name for an icon placed on top of the regular icon. It must be a Font Awesome icon name, eg. fa-ban.

stackedIconStyle (string)

This field may contain a string of the icon style for the stacked icon. It must following Font Awesome.  
Some constants is added to help:  
`SOLID`, `REGULAR`, `LIGHT`, `DUETONE` and `THIN`  
**Default is SOLID**

lineAwesome (boolean)

Setting this property to true will make the Icon use the Line Awesome library instead of Font Awesome. The `iconName` must then use Line Awesome icon names instead of Font Awesome icon names. The same iconStyles (SOLID, REGULAR etc) can be used.