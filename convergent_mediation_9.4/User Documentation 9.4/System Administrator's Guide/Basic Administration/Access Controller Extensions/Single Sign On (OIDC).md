Single sign-on (SSO) lets you log in once and access multiple applications using the same credentials. It's a convenient, efficient, and secure way to manage access — if you change your password, it’s updated everywhere, so you don’t need to update it separately in each application.

_Log_ _in with SSO_

MediationZone supports SSO using an OpenID Connect (OIDC) compliant Identity Provider. Microsoft Active Directory can be configured to act as such an Identity Provider. 

The system can act as a Relaying Party in the OIDC 1.0 flow. Refer for more details: [https://openid.net/specs/openid-connect-core-1\_0.html](https://openid.net/specs/openid-connect-core-1_0.html).

The conceptual diagram below describes the details of the OIDC SSO authentication flow toward Active Directory.

_OIDC SSO Authentication Diagram_

note

**Note!**  
All users authenticated via SSO (and other external identity providers) are automatically assigned to the group “All” in MediationZone, in addition to any groups configured in the Access Controller or sourced from the OIDC provider. If a user is only a member of “All,” they can log in but do not have any permissions or access rights—this is equivalent to having no SSO group assignments. If they are also a member of another group that exists in MediationZone, they receive the rights and permissions of that group. The “All” group exists to ensure every user has at least one group association, but it does not affect user authorization unless explicitly configured by an administrator.

**Note!**  
All users authenticated via SSO (and other external identity providers) are automatically assigned to the group “All” in MediationZone, in addition to any groups configured in the Access Controller or sourced from the OIDC provider. If a user is only a member of “All,” they can log in but do not have any permissions or access rights—this is equivalent to having no SSO group assignments. If they are also a member of another group that exists in MediationZone, they receive the rights and permissions of that group. The “All” group exists to ensure every user has at least one group association, but it does not affect user authorization unless explicitly configured by an administrator.

Configuration
-------------

To turn on SSO several properties need to be added to the platform and will take effect after a platform restart. If a proxy is needed, follow the information on [https://infozone.atlassian.net/wiki/x/Z\_39F](https://infozone.atlassian.net/wiki/x/Z_39F) to add proxy properties to Platform. The following properties are mandatory.

**Property**

**Description**

_auth.oidc.rp.client.id_

Default value ""

Client ID provided by Identity Provider. If it is not present, the SSO functionality is disabled.

_auth.oidc.rp.provider.url_

Default value ""

Provide the Base URL to the associated Identity Provider. This URL, concatenated with \`/.well-known/openid-configuration\`, must retrieve the OpenID Provider's configuration as per the OpenID Connect Discovery specification.

Example: https://login.microsoftonline.com/<tenant\_ID>/v2.0

_auth.oidc.rp.provider.name_

Default value ""

The name of the provider needs to be Azure if it is used and groups are returned as uids.

_auth.oidc.rp.groupPath_

Default value "roles"

Path in ID Token or UserInfo object to find an array of users Access groups as defined by the Access Controller, separated with a dot (.). The groups should be an array of Strings.

**Example: Groups array in an object**

**Here the groups array is inside an object.**  
{ myObject : { myGroups : \[ "myGroup1", "mygroup2" \] } }

**The path should then be:**  
groupPath: myObject.myGroups

When the group's array is directly under UserInfo then groupPath is just the name of the group's array.

_auth.oidc.rp.auth.method_

Default value "CLIENT\_SECRET\_BASIC"

Available authentication methods are _CLIENT\_SECRET\_BASIC_ and _PRIVATE\_KEY\_JWT_

The following property is mandatory when _CLIENT\_SECRET\_BASIC_ is used as an authentication method:

**Property**

**Description**

_auth.oidc.rp.client.secret_

Default value ""

This property sets the relevant Client Secret. Needs to be encrypted.

You need to add the following values to the OIDC provider as redirect URLs:

**Property**

**Description**

User Interface

http(s)://<hostname>:<ui-webserver-port>/desktop/sso

Desktop Launcher

http(s)://<hostname>:<platform-webserverport>/launch/api/desktop/v1/sso

The following properties are mandatory when _PRIVATE\_KEY\_JWT_ is used as an authentication method:

**Property**

**Description**

_auth.oidc.rp.auth.jwt.keystorePath_

Default value ""

Path to JKS keystore when _PRIVATE\_KEY\_JWT_ is used

_auth.oidc.rp.auth.jwt.alias_

Default value ""

Alias for key in keystore when _PRIVATE\_KEY\_JWT_ is used

_auth.oidc.rp.auth.jwt.keystorePassword_

Default value ""

Keystore password when _PRIVATE\_KEY\_JWT_ is used, needs to be Encrypted by MediationZone.

_auth.oidc.rp.auth.jwt.keyPassword_

Default value ""

Key password when _PRIVATE\_KEY\_JWT_ is used, needs to be Encrypted by eMediationZone.

The following properties are optional:

**Property**

**Description**

_auth.oidc.rp.scopes_

Default value ""

Optional additional scopes. Default scopes are openid, profile, and email.

_auth.oidc.rp.claims.username_

Default value ""

Claim to use as the user name, if not specified _sub_ will be used. This value should be unique. 

_auth.oidc.rp.auth.jwt.keyId_

Default value ""

Optional Key ID for JWT header when _PRIVATE\_KEY\_JWT_ is used

_auth.oidc.rp.group.syncDisabled_

Default value false.

Disable group synchronization from Identity Provider. When this is true groups are set manually on each SSO User.

auth.oidc.rp.group.default

Default value ""

When Group Sync is disabled a default group can be added to users logged in through SSO

auth.oidc.rp.multigroupsync.defaultGroup

Default value ""

This property assigns a default group to the user who is a member of multiple groups when the user **logs in for the first time**. It takes effect only when the group synchronization is enabled. The default group can be changed after logging in and must be one of the member groups. Changes made to the default group after logging in will persist in the next login.

_auth.oidc.rp.auth.debug_

Default value false.

Set this to true during the implementation of SSO Access to get more information.

auth.oidc.request.max.buffer.size

The `auth.oidc.request.max.buffer.size` and `auth.oidc.response.max.buffer.size` properties control the maximum size of the request and response buffers for OIDC authentication. The default buffer size is 8192 bytes and can be increased up to 512 KB if needed.  
Adjusting these values may be necessary if authentication requests or responses contain large tokens or headers, for example, when users belong to many groups or groups with long names.

auth.oidc.response.max.buffer.size

See the description above

Use the following command to add the properties:

**Example - Topo**

**Azure as Identity Provider**  
When Azure is used as an ID provider, be sure to set the property _auth.oidc.rp.provider.name_ to Azure to be able to fetch the groups. Then the groups are fetched from Microsoft Graph REST API. A request to the user's endpoint to get the group membership is performed. Make sure to add API Permission GroupMember.Read.All in Azure.

Private Key Authentication
--------------------------

When the _method: "PRIVATE\_KEY\_JWT"_ is used, you need to create a Java Keystore in JKS format using an EC or RSA algorithm. The signing algorithm of the JWT used to authenticate to the Token Endpoint will be RS256 for RSA keys and ES256 for EC keys.

The script below shows how these can be generated. Note that this will generate a self-signed certificate, which is not suitable for use in publicly exposed interfaces. Make sure to set the parameters at the beginning of the script before execution. This script produces the `ssokeystore.jks`. It also produces the file `publicCert.pem`, this file should be uploaded to the ID provider in advance.

**Example - How to generate a self-signed certificate**