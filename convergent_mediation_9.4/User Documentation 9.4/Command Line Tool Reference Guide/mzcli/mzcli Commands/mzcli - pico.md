**Usage**

\[\] Add a Group Usage: -add \[options\] GroupName Delete a Group Usage: -delete GroupName List Groups Usage: -list GroupName View Running Groups & Processes Usage: -view Pico Name \]\]>

This command is used to:

*   View, add, or delete EC groups.
    
*   List running EC groups and processes
    

Options
-------

**Option**

**Description**

\[-add\]

Use `pico -add` to add an EC group to the system.  

\[-delete <group name>\]

Use `pico -delete` to delete an EC group from the system.

\[ -list \]

Use `pico -list`  to list configured EC groups.

\[-view\]

Use `pico -view` to view the status of running groups and processes.

**Example - How to add an EC group**

text

See also [https://infozone.atlassian.net/wiki/x/Orn9F](https://infozone.atlassian.net/wiki/x/Orn9F).

Return Codes
------------

Listed below are the different return codes for the `pico` command:

**Code**

**Description**

0

Will be returned if the command was successful, or if arguments are missing.

1

Will be returned if arguments can not be parsed

2

Will be returned if the communication with the Platform fails.

3

Will be returned if checking of user privileges failed, or if pico already exists when trying to add a new pico.

4

Will be returned if the user does not have permission to add or delete picos.

5

Will be returned if an unexpected error occurs.