INLINE

The `metric` objects represent values that are extracted from `KDR` UDRs and aggregated according to the tree structure in the model. Expressions are applied on the various fields in the UDRs to calculate a value, e g a sum, average, or min/max value.

The following JSON schema describes the data format of the `metric` object type:

text

**Property**

**Description**

fun

`fun` must contain a string that identifies one of the following aggregation functions:

*   `avg` - This function yields the average result of the `expression`.
    
*   `min` - This function yields the minimum result of the `expression`.
    
*   `max` - This function yields the maximum result of the `expression`.
    
*   `sum` - This function yields the sum of results from `expression`.
    

expr

`expr` must contain an arithmetic or relational expression (or combination thereof) based on the fields in the `KDR` input and/or constant values.

Syntax: `"<KDR.type>" : "<expression>"` 

The functions and operators that you can use in expressions are described below.

Conditional functions:

*   `isSet(<field>)` - Returns 1 if the field is set to a value, otherwise 0
    
*   `isNotSet(<field>)` - Returns 1 if the field is _not_ set to a value, otherwise 0
    

Operators:

*   `+` - Addition
    
*   `-` - Subtraction/negation
    
*   `*` - Multiplication
    
*   `/` - Division
    

Relational operators:

*   `=` - Equal
    
*   `!=` - Not equal
    
*   `>` - Greater than
    
*   `<` - Less than
    

A relational expression or sub-expression evaluates to 1 if it is true, or 0 if it is false.

You can use parentheses to modify the order of the operations, i e apply precedence rules.

**Example - Expressions**

Arithmetic expression:

text

Expression using conditional function: 

text

Relational expression: 

text

In the case of division by zero, the value of the output of the expression will be positive infinity, negative infinity, or NaN (Not a Number) as defined in the JVM specification.

**Example - JSON Representation**

text