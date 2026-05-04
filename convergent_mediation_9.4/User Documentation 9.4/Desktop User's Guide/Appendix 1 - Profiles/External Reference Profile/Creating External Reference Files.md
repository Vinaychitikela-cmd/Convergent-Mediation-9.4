In the External Reference Profile, you may specify a properties file that contains the External Reference values.

note829b351b-6920-46e5-b523-8780c1556367

**Note!**

The Properties file should reside on the MediationZone Platform Container host.

If you are using characters encoded with something other than ISO-8859-1 in your properties file for External References, the properties file has to be converted to ASCII by using the Java tool native2ascii. For further information about using native2ascii, see the JDK product documentation.

If you have a large number of external references, this may impact the workflow startup time. It is therefore recommended that you do not exceed 1000 external references per file. If you require a number greater than 1000, split the references across multiple files and profiles.

**Note!**

The Properties file should reside on the MediationZone Platform Container host.

If you are using characters encoded with something other than ISO-8859-1 in your properties file for External References, the properties file has to be converted to ASCII by using the Java tool native2ascii. For further information about using native2ascii, see the JDK product documentation.

If you have a large number of external references, this may impact the workflow startup time. It is therefore recommended that you do not exceed 1000 external references per file. If you require a number greater than 1000, split the references across multiple files and profiles.

Properties File Format
----------------------

A properties file contains key-value pairs. The typical format of a properties file is:

textwide1800

The Value data type can be a string, a boolean, a password, or a numeric value. Boolean values can be represented by `true`, `false`, `yes`, or `no`, and are not case-sensitive.

Password values must be represented by a string encrypted by the command `mzsh` `encryptpassword`.

If the file contains two or more identical keys with different values, the last value is applied.

Add a slash ("\\") to continue the value on the next line. If the value is a multi-line string, use ("\\n\\") to separate the rows.

textwide1800

### Updating Value Types

When you import an External Reference File into an External Reference Profile, the **Value Type** for all keys is set to `String` by default.

For example, the following External Reference file (ExtRef.txt) contains three keys with different kinds of values:

wide1800

After you import the file, all keys are shown with the Value Type set to String, and the list and map values are displayed as raw JSON strings:

_External Reference Profile – Properties File View Screen_

To display the values correctly, you must update the Value Type for each key. In the **External Reference Profile**:

1.  Open the imported External Reference File.
    
2.  In the **Value Type** column, double‑click the value you want to change.
    
3.  In the **Edit External Reference Definition** window, select the correct Value Type (for example, List or Map), and confirm.
    

The list and map values are then parsed and shown in a readable format:

_External Reference Profile – Properties File View Screen with Keys added_

note4d0597a51f8e

**Note!**  
All leading and trailing spaces around keys and values are ignored when the file is imported. For example, the following entries are treated as equivalent:

MY\_STRING=A string value  
MY\_STRING = A string value

**Note!**  
All leading and trailing spaces around keys and values are ignored when the file is imported. For example, the following entries are treated as equivalent:

MY\_STRING=A string value  
MY\_STRING = A string value