To open the IPDR SP agent configuration dialog from a workflow configuration, you can do either one of the following:

*   double-click the agent icon
    
*   select the agent icon and click the **Edit** button
    

The IPDR SP Agent Configuration consists of the following tabs:

1

General Tab
===========

The **General** tab contains configurations related to the Connection Type, IPDR SP template and Connection Details. There are two types of connection:

_IPDR SP General Tab_

IPDR SP supports the ability to have single or multiple sessions for the communication of different types of records. Below is an example to show how a single session and multiple session connection will look like:

**Example - Difference between Single and Multiple Sessions**

Example CSV File with the format <Exporter Address>,<Port>,<Session Id>.

Single Session: TCP/IP connection is established for each row. Therefore, in this example, 3 TCP/IP connection will be established.

Multi Session: TCP/IP connection is established according to the Exporter Address and Port found. In this example, 2 TCP/IP connection will be established.

**Setting**

**Description**

**Connection Type**

Single Session

Single session with single TCP/IP connection.

Multi Session

Multiple session with single TCP/IP connection.

Enable Template Negotiation

Select this option to have the IPDR SP agent enable the template negotiation. By selecting this option will enable the **IPDR SP Template Profile** field. Only available for Single Session.

Click **Browse** to select a predefined IPDR SP Template Profile. The profile contains details about the IPDR Service Definition and Template Fields.

For further information, see IPDR SP Template Profile .

You have two options to import or add the exporter information as follows:

22

Exporter Information Provider - CSV File
----------------------------------------

_IPDR SP agent configuration - General tab (via CSV File option)_

**Setting**

**Description**

**Exporter Information Provider**

CSV File

Select this option to have the IPDR SP Agent import a CSV file containing the Exporter Address, Exporter Port and Session Id. By selecting this option will enable the **CSV Directory** and **CSV File Regexp** fields.

note581009fc-426f-4718-9a4c-c2b3f4194f1a

**Note!**

The format of the CSV file will have to be in the order of: <Exporter Address>,<Port>,<Session Id>. Eg. 10.60.10.100,4737,9

**Single Session**

For a CSV file with multiple rows when configured for single session, the TCP/IP connection will be established for each row(s) of Exporter Address and Port.

**Multiple Session**

For a CSV file with multiple rows, when configured for multi session, only 1 TCP/IP connection will be established for the same Exporter Address and Port.

Using Session Id 0 is not allowed for multi session. Any rows containing Session Id 0 would be skipped.

**Note!**

The format of the CSV file will have to be in the order of: <Exporter Address>,<Port>,<Session Id>. Eg. 10.60.10.100,4737,9

**Single Session**

For a CSV file with multiple rows when configured for single session, the TCP/IP connection will be established for each row(s) of Exporter Address and Port.

**Multiple Session**

For a CSV file with multiple rows, when configured for multi session, only 1 TCP/IP connection will be established for the same Exporter Address and Port.

Using Session Id 0 is not allowed for multi session. Any rows containing Session Id 0 would be skipped.

note44d75cea-6c14-46cb-b3c8-690cd0d159e3

**Note!**

The CSV Connection Details listed in the table will not be used when this option is selected.

**Note!**

The CSV Connection Details listed in the table will not be used when this option is selected.

CSV Directory

This option is enabled if the **CSV File** option is selected.

Enter the location of the CSV file for the agent to import the exporter connection details from.

CSV File Regexp

This option is enabled if the **CSV File** option is selected.

Enter the regex value or filename of the CSV file for the agent to import the exporter connections details from.

notea79be451-1b8c-411e-b7f6-faa13a3f730c

**Note!**

When there is more than one file that matches the regex value, the agent will collect the file with the latest modified file timestamp.

**Note!**

When there is more than one file that matches the regex value, the agent will collect the file with the latest modified file timestamp.

Exporter Information Provider - Table
-------------------------------------

_IPDR SP agent configuration - General tab (via Table option)_

**Setting**

**Description**

**Exporter Information Provider**

Table

Select this option to **Add**, **Edit** and **Remove** the following exporter details:

_IPDR SP agent configuration - Add Exporter Address_ _dialog_

*   **Exporter Address**: Enter the IP address or the hostname of the IPDR exporter.
    
*   **Exporter Port**: Enter the port of the IPDR exporter.
    
*   **Session Id**: Enter the session id for the IPDR exporter.
    

note046f06a3-d7b0-4c90-943e-11587e1766f5

**Note!**

**Single Session**

If the Session Id is set to 0, the exporter will always select the first session id that is advertised, especially when there are more than one session being hosted by the exporter.

It is thereby recommended to use 0 when the exporter is hosting only a single session.

**Multi Session**

Using Session Id 0 is not allowed for multi session. Any rows containing Session Id 0 would be skipped. You must start from Session Id 1.

**Note!**

**Single Session**

If the Session Id is set to 0, the exporter will always select the first session id that is advertised, especially when there are more than one session being hosted by the exporter.

It is thereby recommended to use 0 when the exporter is hosting only a single session.

**Multi Session**

Using Session Id 0 is not allowed for multi session. Any rows containing Session Id 0 would be skipped. You must start from Session Id 1.

Advanced Properties Tab
=======================

The **Advanced** tab contains additional properties that can be configured for the IPDR SP agent.

_IPDR SP agent configuration - Advanced Properties tab_

For further information on other properties that you can configure, refer to the **Properties** field.