You manage XML parsing in UFDL by applying the `xml_schema` construct.

\] { };\]\]>

The XML Schema Options
----------------------

The following XML schema options are available:

*   output\_encoding - Use this option to specify the type of encoding used. See the official Java SE Documentation from Oracle for information regarding supported encodings.
    
*   schemaLocation - Use this option to specify the location of a schema that contains qualified schema constructs.
    
*   handle\_as\_string - Use this option to specify any other data type to be handled as a string data type. The example below results in all decimal data type to be handled as string.
    

note

**Note!**

Only one XML schema option can be used.

**Note!**

Only one XML schema option can be used.

The XML Schema Elements
-----------------------

MediationZone follows the w3schools website for XML Schema Elements, [https://www.w3schools.com/xml/schema\_elements\_ref.asp](https://www.w3schools.com/xml/schema_elements_ref.asp), with exceptions listed on page [https://github.com/digitalroute/mz-example-workflows/blob/master/ultra\_xml/limitations\_examples.txt](https://github.com/digitalroute/mz-example-workflows/blob/master/ultra_xml/limitations_examples.txt).

For examples of what is not supported, see [https://github.com/digitalroute/mz-example-workflows/blob/master/ultra\_xml/dr\_xml\_schema.bnf](https://github.com/digitalroute/mz-example-workflows/blob/master/ultra_xml/dr_xml_schema.bnf).

note

**Note!**

If you want to use a union type, you must set the property `mz.ultra.xml.restrictions` according to your requirements. If you want to use unions and restrictions inside of unions, set this property to `union`. If you want to use restrictions everywhere, including inside the union type, set this property to `on`. For further information, see Platform Properties.

**Note!**

If you want to use a union type, you must set the property `mz.ultra.xml.restrictions` according to your requirements. If you want to use unions and restrictions inside of unions, set this property to `union`. If you want to use restrictions everywhere, including inside the union type, set this property to `on`. For further information, see [Platform Properties](/wiki/spaces/MD94/pages/352086384/Platform+Properties).