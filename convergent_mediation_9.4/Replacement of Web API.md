The Web API has been replaced with the Operations REST Interface. The commands and the reply has been changed. For example the reply from the GET workflow status command:

**Web API**

**Operations REST Interface**

ec1 STARTED 4 MZ1290001112344\_1 Default.disk.workflow\_1 RUNNING\_STATE false

Look for Web API commands used in your scripts and/or third party products:

**Example of URL for 8.3**  
`http://localhost:9000/webapi/v1/workflows/MZ1290001112344_1`

See the documentation for the Operations API for information on the particular commands used: [https://infozone.atlassian.net/wiki/x/bbv8F](https://infozone.atlassian.net/wiki/x/bbv8F) .