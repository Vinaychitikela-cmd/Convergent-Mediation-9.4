To open the HTTP/2 Client agent configuration dialog from a workflow configuration, you can do either one of the following:

*   double-click the agent icon
    
*   select the agent icon and click the **Edit** button
    

The agent configuration contains three tabs:

11falselistfalse

Client Tab
==========

_HTTP/2 Client Agent Configuration - Client tab_

The **Client** tab contains the following settings:

**Setting**

**Description**

**Settings**

Use SSL

Select this option to use the SSL.

Security Profile

SecurityProfileSettingtrue

Min Connections Per Destination

Specify the minimum number of connections towards an endpoint (identified by host:port) that the agent will try to maintain. A value of 0 indicates "no minimum". This is not a hard limit as there could be more connections created during the spike in traffic. For more details see [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352078572/HTTP+2+Client+Agent+Configuration#%5BinlineExtension%5DAlgorithm-for-Minimum-Connections](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352078572/HTTP+2+Client+Agent+Configuration#%5BinlineExtension%5DAlgorithm-for-Minimum-Connections).

Min Connections Per Destination Check Interval (s)

Specify how often you wish to check the established connections. A value of 0 indicates "no check will be performed". After each interval, the agent will try to create additional connections to achieve number set in the **Min Connections Per Destination** parameter. No connections will be shut down if the current number of connections is greater than the number set in **Min Connections Per Destination**. For more details, see [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352078572/HTTP+2+Client+Agent+Configuration#%5BinlineExtension%5DAlgorithm-for-Minimum-Connections](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352078572/HTTP+2+Client+Agent+Configuration#%5BinlineExtension%5DAlgorithm-for-Minimum-Connections).

Default connection concurrent streams

The initial value of concurrent streams that the client would like to handle per connection. The default value is 1000.

note90edebc9-3c19-4365-80b9-426f0f75ddd2

**Note!**

This value may be overridden by any value sent by server.

**Note!**

This value may be overridden by any value sent by server.

**Timeout**

Request Timeout (sec)

Enter the timeout period in seconds for the request to the HTTP/2 client to wait for a response before timing out.

Idle Timeout (sec)

The timeout period in seconds for the HTTP/2 client to wait for a response before the remote peer enters an inactive state.

**Queue Settings**

Max Requests Queued Per Destination

The size of the message queue in the Jetty server. The default value is 20000.

note0766268e-8c73-4f28-8e0b-a41e13ad8ed4

**Note!**

Use this property to manage the memory usage. It is recommended that the EC or ECD running the workflow have xmx that is at the minimum (message size X queue size), otherwise there is a risk for out of memory errors.

**Note!**

Use this property to manage the memory usage. It is recommended that the EC or ECD running the workflow have xmx that is at the minimum (message size X queue size), otherwise there is a risk for out of memory errors.

Retry Interval For full Queues (ms)

A millisecond value to indicate the time it will take for the request to try again when the queue is full.

Max Retries For Full Queue

When the Route Error UDR option is checked, this field will be enabled. This field will indicate how many times the request will attempt to retry before routing it to Error UDR.

Route Error UDR

if this option is selected, the request will attempt to be received by the agent until it reached the maximum amount of retries. Once the threshold is reached, the request will be stored in an Error UDR and sent as an output from the HTTP/2 client agent. If this option is not selected, the request will attempt the retries for an indefinite amount of time, until the workflow is terminated.

**Server Monitor**

Use HTTP2 Server Monitor

Select this option to monitor the connection status of all servers that the agent has sent requests to. The monitoring is done by sending regular ping messages to the servers. If the servers are not responding, or there are other communication errors, they will be indicated as Unavailable. A list of the Available and Unavailable servers are available in two MIM values: `Available Servers` and `Unreachable Servers`.

Ping Interval (s)

Define the ping message interval for the Server Monitor. The time unit is seconds and 10 seconds is default.

**Cookies**

Add Cookies to Request Headers

When this option is selected (default), the agent stores cookies from previous HTTP responses in a cookie store. There will be separate cookie storage maintained per agent for both HTTP/1 and HTTP/2 client instances. For each new request, the agent checks the cookie store and automatically adds any matching cookies to the request headers, provided they are not expired and match the request’s destination path.

### Algorithm for Minimum Connections

In case there is a need to run more than one connection towards an endpoint (identified by host:port) irrespective of current traffic, there is an option to configure that using **Min Connections Per Destination** and **Min Connections Per Destination Check Interval(s)** parameters.  
At the beginning, the agent will try to establish the number of connections set in **Min Connections Per Destination** and then later try to keep number of open connections for each endpoint. As some connections can be shut down due to any reason, the agent will try to check its status at regular intervals. These check intervals are configured in **Min Connections Per Destination Check Interval(s)** parameter.

noted4034afb-3c0d-4e3f-86f8-7de468182d9d

**Note!**

The connections are used by the agent in Round Robin manner. The agent will never try to close a valid connection.

**Note!**

The connections are used by the agent in Round Robin manner. The agent will never try to close a valid connection.

OpenAPI Tab
===========

_HTTP/2 Client Agent Configuration - OpenAPI tab_

The **OpenAPI** tab contains the following settings:

**Setting**

**Description**

Use OpenAPI Profile

Select this option if you want the agent to use the OpenAPI profile(s).

OpenAPI Profile

Browse and select the profile to be used. This field is enabled when the **Use OpenAPI Profile** option is selected.

Click **Browse** to search for the available OpenAPI profiles.

**Warning!**

There are no limits to the number of profiles users can select. However, by selecting a large number of OpenAPI profiles will have significant impact on the overall performance of the workflow.

Enable Validation

Select this option if you want to validate the OpenAPI profile.

**Warning!**

Turning this option ON will have a very significant performance impact on the overall performance of the flow. When validation is enabled, each payload will be validated against the Open API schema, an operation that can be very resource-intensive. We recommend to only enable this setting during development and testing and to disable it in a stable production environment.

note49c358be-f762-4e4a-9b32-c187dc3bbae5

**Note!**

Strict validation is applied against the OpenAPI specification due to the upgrade of third party libraries. For Example, if the response contains the body but the schema doesn't expect the response to contain body then it will causing validation failure. Refer to this link for further information [https://bitbucket.org/atlassian/swagger-request-validator/issues/246/validator-does-not-check-a-response-body](https://bitbucket.org/atlassian/swagger-request-validator/issues/246/validator-does-not-check-a-response-body).

**Note!**

Strict validation is applied against the OpenAPI specification due to the upgrade of third party libraries. For Example, if the response contains the body but the schema doesn't expect the response to contain body then it will causing validation failure. Refer to this link for further information [https://bitbucket.org/atlassian/swagger-request-validator/issues/246/validator-does-not-check-a-response-body](https://bitbucket.org/atlassian/swagger-request-validator/issues/246/validator-does-not-check-a-response-body).

Authentication Tab
==================

The **Authentication** tab contains settings for the following Authentication types:

22

If **None** is selected, the authentication is not enabled.

Basic Authentication Type
-------------------------

_HTTP/2 Client Agent Configuration - Basic authentication type_

**Setting**

**Description**

Username

Enter a username for an account on the remote server. The username must not include colon (:) characters.

Password

Enter the password associated with the username.

OAuth 2.0 Authentication Type
-----------------------------

_HTTP/2 Client Agent Configuration - OAuth 2.0 authentication type_

**Setting**

**Description**

Use SSL

If you want to use encryption, select this checkbox.

Security Profile

SecurityProfileSettingtrue

Grant Type

Select the grant type:

*   **Client Credentials**  
    The agent fetches the access token from the **Access Token URI** during initialization, using client id and client secret for basic authentication. The credentials are base64 encoded and sent in the header of the request.  
    The response contains an access token, which is then used in subsequent requests.
    
*   **Resource Owner Password Credentials**
    
    The agent fetches the access token from the **Access Token URI** during initialization, using the following credentials for authentication:
    
    *   Client ID
        
    *   Client Secret
        
    *   Username
        
    *   Password
        
    
    The credentials are sent in the request body. The response contains an access token, which is then used in subsequent requests. 
    

Client Authentication Type

Select the client authentication method:

*   **client\_secret\_basic** - The credentials are encoded in base64 and sent in the request header.
    
*   **client\_secret\_post** - The credentials are sent in the request body.
    

Client ID

Enter the unique client identifier issued by the authorization server.

Client Secret

Enter the client's secret.

Username

Enter the resource owner username, this can be the end-user granting access to a protected resource. This field is required when you have selected **Resource Owner Password Credentials** from the drop-down list **Grant Type**.

Password

Enter the password associated with the username. This field is required when you have selected **Resource Owner Password Credentials** from the drop-down list **Grant Type**.

Access Token URI

Enter the URI where the access token can be obtained.

Base URL Property Name

notefa0612b8-3d5f-4398-b857-7ce942f1128b

**Note!**

In an event where authorization server provided a base url value in the access token response that needed to be use in the subsequent HTTP request,  
overriding the host field of the RequestCycle UDR configured in the APL can be done by providing the property name which contain this value.

**Note!**

In an event where authorization server provided a base url value in the access token response that needed to be use in the subsequent HTTP request,  
overriding the host field of the RequestCycle UDR configured in the APL can be done by providing the property name which contain this value.

Enter the property name from access token response which contains the base url value for the subsequent HTTP request.

**Example - Access Token Response With Additional Property**

In above example, "instance\_url" is the property name which contains the base url value for the subsequent HTTP request.

Token expiration override (sec)

Enter a time in seconds when you would like to refresh the access token prior to the expiration. This allows the application to obtain a new access token without the user's interaction. 

Additional Parameters

Some authentication servers may require additional parameters in the body of the token requests. To add a parameter, click the **Add** button and then enter the name of the parameter in the **Key** field and the value of the parameter in the **Value** field.

Do not use escape characters in the value field, these will be added automatically by the HTTP2 Client agent. For instance, "https://example.com/" will be sent as "https%3A%2F%2example.com%2F".

note2522924a-8528-4d61-a927-a07f83379635

**Note!**

If an agent is configured on the Authentication Tab to use OAuth 2.0, an additional step may be required if the token needs to be obtained via HTTPS protocol.

The HTTP/2 Client internally uses the Java built-in HTTP Client to obtain a token. If a certificate is required to contact the authentication server, the proper certificate has to be put into the default certificates file for the respective JDK distribution used.

**Example for OpenJDK 64-Bit Server VM Zulu17.40+19-CA**

**Note!**

If an agent is configured on the Authentication Tab to use OAuth 2.0, an additional step may be required if the token needs to be obtained via HTTPS protocol.

The HTTP/2 Client internally uses the Java built-in HTTP Client to obtain a token. If a certificate is required to contact the authentication server, the proper certificate has to be put into the default certificates file for the respective JDK distribution used.

**Example for OpenJDK 64-Bit Server VM Zulu17.40+19-CA**

cd $JAVA\_HOME/lib/security
keytool -import -alias mycert -keystore cacerts -file oauth2Host.cert

Nnrf Access Token Authentication Type
-------------------------------------

HTTP/2 Client Agent Configuration - NNRF Access Token authentication type

**Setting**

**Description**

Authorization Server (NRF)

Enter the full URL path for the authorization server. If you enter an https URL, you must select the checkbox **Use SSL**.

Use SSL

If you want to use encryption, select this checkbox.

Security Profile

If you prefer to use a secure connection, click **Browse** to select a security profile with certificate and configuration. Refer to [Security Profile](https://infozone.atlassian.net/wiki/x/04uqBg) for more information.

NF Instance ID

Enter the NF instance ID of the server that you want to send requests from.

Scope

Enter a string for the service(s) that you want to use, separated by whitespaces.

**Optional Parameters**

NF Type

The NF type available for selection is CHF (charging function). If you select this setting, you must also select the **Target NF Type**.

This is included in an access token request for an NF Type but not for a specific NF/NF service instance.

Target NF Instance ID

Enter the NF instance ID of the server for which the access token is requested.

This is included in an access token request for a specific NF service provider and shall contain **NF Instance ID** of the specific NF service provider. 

Target NF Type

The NF type available for selection is CHF (charging function). If you select this setting, you must also select **NF Type**.

This is included in an access token request for an NF Type but not for a specific NF/NF service instance.

Requester FQDN

Enter the Requester FQDN (Fully Qualified Domain Name). This is used by the NRF (Network Repository Function) to validate that the requester NF service consumer is allowed to access the target NF service provider.

Target NF Set ID

Enter the Target NF Set ID of the consumer profile. This is included in the access token request of the NF type.

Target NF Service Set ID

Enter the Target NF Service Set ID of the consumer profile. This is used by the NRF (Network Repository Function) to validate that the requester NF service consumer is allowed to access the target NF service instance.

Hnrf Access Token URI

Enter the Hnrf URI where the access token can be obtained.

Source NF Instance ID

Enter the Source NF Instance ID of the service provider. This contains the NF Instance ID of the source NF to collect data from the NF service provider. 

**Requester PLMN**

_HTTP/2 Client Agent Configuration - NNRF Access Token authentication type (Requester PLMN)_

**PLMN ID**

MCC

Enter the mobile country code (MCC) for the Requester PLMN (Public Land Mobile Network) ID If you enter values for the PLMN ID, you must enter values for the **Target PLMN ID - MCC**.

MNC

Enter the mobile network code (MNC) for the Requester PLMN (Public Land Mobile Network) ID. If you enter values for the PLMN ID, you must enter values for the **Target PLMN ID - MNC**.

Customize Format

Select this option to enter customized formats for the Requester PLMN ID. The supported format is JSON. 

For more information, refer to 3GPP TS 29.510 Technical Specification.

note46007564-573d-4c60-a125-af6dca356c2c

**Note!**

By selecting this option, the above **MCC** and **MNC** fields will be disabled.

**Note!**

By selecting this option, the above **MCC** and **MNC** fields will be disabled.

**Target PLMN**

_HTTP/2 Client Agent Configuration - NNRF Access Token authentication type (Target PLMN)_

**Target PLMN ID**

MCC

Enter the mobile country code (MCC) for the Target PLMN (Public Land Mobile Network) ID. This value is required if you have opted to enter the value for **Requester PLMN ID - MCC**.

MNC

Enter the mobile network code (MNC) for the Target PLMN (Public Land Mobile Network) ID. This value is required if you have opted to enter the value for **Requester** **PLMN ID - MNC**.

Customize Format

Select this option to enter customized formats for the Target PLMN ID. The supported format is JSON. 

For more information, refer to 3GPP TS 29.510 Technical Specification.

note3302df8e-14e6-4fa5-b183-5195be0238db

**Note!**

By selecting this option, the above **MCC** and **MNC** fields will be disabled.

**Note!**

By selecting this option, the above **MCC** and **MNC** fields will be disabled.

**Target SNPN**

_HTTP/2 Client Agent Configuration - NNRF Access Token authentication type (Target SNPN)_

MCC

Enter the mobile country code (MCC) for the Target SNPN (Standalone Non-Public Network).

MNC

Enter the mobile network code (MNC) for the Target SNPN (Standalone Non-Public Network).

NID

Enter the network identifier (NID) for the Target SNPN (Standalone Non-Public Network).

Customize Format

Select this option to enter customized formats for the Target SNPN. The supported format is JSON. 

For more information, refer to 3GPP TS 29.510 Technical Specification.

notec2ba141d-4277-4560-8db0-001031212622

**Note!**

By selecting this option, the above **MCC**, **MNC** and **NID** fields will be disabled.

**Note!**

By selecting this option, the above **MCC**, **MNC** and **NID** fields will be disabled.

**Requester S-NSSAI List**

_HTTP/2 Client Agent Configuration - NNRF Access Token authentication type (Requester S-NSSAI List)_

S-NSSAI List

Enter the Requester S-NSSAI(s) (Single Network Slice Selection Assistance Information) of the service provider. 

This is included during an access token request for an NF type and not for a specific NF / NF service instance.

Customize Format

Select this option to enter customized formats for the Requester S-NSSAI list. The supported format is JSON. 

For more information, refer to 3GPP TS 29.510 Technical Specification.

noteeecfc0b2-4998-4b54-91fe-5357a4d2c5d0

**Note!**

By selecting this option, the above **S-NSSAI List** field will be disabled.

**Note!**

By selecting this option, the above **S-NSSAI List** field will be disabled.

**Target S-NSSAI List**

_HTTP/2 Client Agent Configuration - NNRF Access Token authentication type (Target S-NSSAI List)_

Target S-NSSAI list

Enter the Target S-NSSAI(s) (Single Network Slice Selection Assistance Information) of the service provider. This list may be included for NF type access token request but not for a specific NF/NF service instance. 

Customize Format

Select this option to enter customized formats for the Target S-NSSAI list. The supported format is JSON. 

For more information, refer to 3GPP TS 29.510 Technical Specification.

notef2c39718-1e87-4b2b-8215-3a1fe95f48cf

**Note!**

By selecting this option, the above **Target S-NSSAI List** field will be disabled.

**Note!**

By selecting this option, the above **Target S-NSSAI List** field will be disabled.

**Requester PLMN List**

_HTTP/2 Client Agent Configuration - NNRF Access Token authentication type (Requester PLMN List)_

PLMN List

Enter the Requester PLMN (Public Land Mobile Network) of the service producer. 

Customize Format

Select this option to enter customized formats for the Requester PLMN list. The supported format is JSON. 

For more information, refer to 3GPP TS 29.510 Technical Specification.

note4481d47b-e70c-4cc0-b53b-fc43cf0125f7

**Note!**

By selecting this option, the above **Requester PLMN List** field will be disabled.

**Note!**

By selecting this option, the above **Requester PLMN List** field will be disabled.

**Requester SNPN List**

_HTTP/2 Client Agent Configuration - NNRF Access Token authentication type (Requester SNPN List)_

SNPN List

Enter the Requester SNPN (Standalone Non-Public Network) of the service producer. 

Customize Format 

Select this option to enter customized formats for the Requester SNPN list. The supported format is JSON. 

For more information, refer to 3GPP TS 29.510 Technical Specification.

note5b3bef2a-4fae-40ea-8d21-4b7d5348b27a

**Note!**

By selecting this option, the above **SNPN List** field will be disabled.

**Note!**

By selecting this option, the above **SNPN List** field will be disabled.

**Target NSI List**

_HTTP/2 Client Agent Configuration - NNRF Access Token authentication type (Target NSI List)_

Target NSI list

Enter the target NSI(s) (Network Slice Instances). This list may be included for NF type access token request but not for a specific NF/NF service instance. 

Customize Format

Select this option to enter customized formats for the Target NSI list. The supported format is JSON. 

For more information, refer to 3GPP TS 29.510 Technical Specification.

note78cac80c-dea8-45b8-ba7f-269a4f24a891

**Note!**

By selecting this option, the above **Target NSI** field will be disabled.

**Note!**

By selecting this option, the above **Target NSI** field will be disabled.

notea959f559-f190-4c78-91f9-77b4864d7c0c

**Note!**

If an agent is configured on the Authentication Tab to use the NNRF Access Token authentication type, an additional step may be required if the token needs to be obtained via HTTPS protocol.

The HTTP/2 Client internally uses the Java built-in HTTP Client to access the NNRF server. If a certificate is required to contact the authentication server, the proper certificate has to be put into the default certificates file for the respective JDK distribution used.

**Example for OpenJDK 64-Bit Server VM**

**Note!**

If an agent is configured on the Authentication Tab to use the NNRF Access Token authentication type, an additional step may be required if the token needs to be obtained via HTTPS protocol.

The HTTP/2 Client internally uses the Java built-in HTTP Client to access the NNRF server. If a certificate is required to contact the authentication server, the proper certificate has to be put into the default certificates file for the respective JDK distribution used.

**Example for OpenJDK 64-Bit Server VM**

cd $JAVA\_HOME/lib/security
keytool -import -alias mycert -keystore cacerts -file nnrfHost.cert

### HTTP/2 Client Proxy

If HTTP traffic is required to be routed through a proxy please look at HTTP Proxy Support in order to configure the proxy.