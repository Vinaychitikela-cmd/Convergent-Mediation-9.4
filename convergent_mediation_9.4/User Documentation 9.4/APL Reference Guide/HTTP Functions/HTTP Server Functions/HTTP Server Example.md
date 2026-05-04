To give an example of how a workflow acting as a HTTP server may be designed, suppose there is an HTML login page requiring login name and password. The login parameters are checked against a user database, opening a new HTML page if authentication succeeds. If not, a new login attempt is requested.

_The login page and the resulting message page for failed authentication_

An example of how such a workflow may be designed is shown below. Each of the Analysis agents will perform a validation, resulting in either the HTTP UDR being sent back with an updated `response` field to the collector, or it is sent unchanged to a subsequent agent.

1.  The `HTTPD` agent sends a request to the `Query` agent which checks that the correct page is requested. If the page does not exist, an error message is sent back to the HTTPD agent on the `not_found` route.
    
2.  If the page exists, the HTTP UDR is routed on to the `Welcome` or `Login` agents, depending on if the login page was addressed.
    
3.  The `Login` agent checks if the user exists in the database. If authentication fails, the HTTP UDR is routed to the `Failure` agent which displays a new page stating the username/password is incorrect.
    
4.  If authentication succeeds, a new page is opened.
    

_A workflow acting as an HTTP server_

note

**Note!**

The data sent to the HTTP agent in the example (the `content` field) is an HTML page. Since UFDL cannot handle the HTML protocol, the field is defined as a string. If, for instance, XML was used instead (which may be handled with UFDL), this would require an Analysis agent, which turned the field into a bytearray and then decoded it (use the APL functions `strToBA` and `udrDecode`).

**Note!**

The data sent to the HTTP agent in the example (the `content` field) is an HTML page. Since UFDL cannot handle the HTML protocol, the field is defined as a string. If, for instance, XML was used instead (which may be handled with UFDL), this would require an Analysis agent, which turned the field into a bytearray and then decoded it (use the APL functions `strToBA` and `udrDecode`).

The Format Definition
=====================

Create an instance of the built-in HTTP format definition. Additional fields may be entered. This is useful mainly for transport of variable values to subsequent agents. In this case, re-usage of the username as parsed from the login page is desired.

  
The Analysis Agents
======================

The Analysis agents handle all validation and response handling.

Query
-----

The query agent checks if the addressed page exists. If it does not, an error message is inserted into the `response` field and the UDR is returned to the collector.

Welcome
-------

Populates the `response` field with an HTML page, and send the UDR back to the collector.

Welcome

HTTPD Doc Example
-----------------

Login

Username

Password

 

"; consume { input.responseType="text/html"; input.response = welcome; udrRoute(input); } \]\]>

Login
-----

Verifies that the user is authenticated, by performing a lookup against a database table.

Success
-------

The `response` field is populated with an HTML page.

Welcome

HTTPD Doc Example
-----------------

Welcome "; final string success2 = "!

[Back to start page](/) "; consume { input.responseType = "text/html"; input.response = success1 + input.username + success2; udrRoute(input); } \]\]>

Failure
-------

The `response` field is populated with an HTML page.

Welcome

HTTPD Doc Example
-----------------

Failed to log in; "; final string failure2 = "

[Back to start page](/) "; consume { input.responseType = "text/html"; input.response = failure1 + input.response + failure2; udrRoute(input); } \]\]>