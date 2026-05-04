You may need to retrieve the content from the `mz.license` file in text. To do so, run the following command:

Below are some important information in the license file

xml\_\_" product="mz"> ...\]\]>

Line 1 - `license name` consists of the customer name, product version and license type.  
Line 3 - `expiration.date` is the date of license expiration.  
Line 4 - `license.type` has either the `PROD` or `DEMO` value.

*   A system with the `DEMO` license type will stop running when the license expiration date is reached.
    
*   A system with the `PROD` license type will continue running when the license expiration date is reached. There will be license violation messages in the _System Logs_.
    
*   The license file will be checked during platform start up and at least once per day to determine the validity of the current license.
    

Line 7 and beyond

*   `licenseditem` is the licensed items included in the product license.