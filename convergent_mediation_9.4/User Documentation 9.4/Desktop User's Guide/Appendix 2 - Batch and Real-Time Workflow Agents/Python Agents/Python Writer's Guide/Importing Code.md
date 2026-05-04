When importing code, use the following prefixes:

*   `python.` : to import Python Module configurations.
    
*   `ultra.`: to import built-in UDR types or Ultra Format configurations.
    
*   `apl.` : to import functions and/or constants from APL Code configurations.
    
*   `.` : to import something relative to any of the items listed above if located in the same folder.
    
*   _<nothing>_ : to import any standard or third party Python module.
    

A good practice is to strive to organize the code in modules for maximum reuse.

note

**Note!**

Always import your Python Module configurations, Ultra Format configurations, and APL Code configurations from the global scope, i.e. not from within a function.

**Note!**

Always import your Python Module configurations, Ultra Format configurations, and APL Code configurations from the global scope, i.e. not from within a function.

**Example - Importing Code to the Python Agent**

text