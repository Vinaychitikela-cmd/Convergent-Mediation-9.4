This section describes the different properties that can be used in the [https://infozone.atlassian.net/wiki/x/Ju39F](https://infozone.atlassian.net/wiki/x/Ju39F) to configure the Platform.

truetruetruetruetruetruetruetrue

**Page navigation:**

16falsedisclisttrue

General Properties
------------------

**Property**

**Description**

_auth.oidc.rp.client.id_

Default value: `""`

Client ID provided by Identity Provider. If it is not present, the SSO functionality is disabled.

_auth.oidc.rp.provider.url_

Default value: `""`

Provide the Base URL to the associated Identity Provider. Read access is required for the /.well-known/openid-configuration file to acquire the relevant Provider Configurations.

_auth.oidc.rp.provider.name_

Default value: `""`

The name of the provider needs to be Azure if it is used and groups are returned as uids.

_auth.oidc.rp.groupPath_

Default value "roles"

Path in ID Token or UserInfo object to find an array of users Access groups as defined by the Access Controller, separated with a dot (.).  
The groups should be an array of Strings.  
Example:  
Here the groups array is inside and object.  
{ myObject : { myGroups : \[ "myGroup1", "mygroup2" \] } }  
The path should then be:  
groupPath: myObject.myGroups  
When the group's array is direct under UserInfo then groupPath is just the name of the group's array.

_auth.oidc.rp.auth.method_

Default value: "CLIENT\_SECRET\_BASIC"

Available authentication methods are _CLIENT\_SECRET\_BASIC_ and _PRIVATE\_KEY\_JWT_

_auth.oidc.rp.client.secret_

Default value: `""`

This is mandatory when _CLIENT\_SECRET\_BASIC_ is used as an authentication method.

This property sets the relevant Client Secret. 

_auth.oidc.rp.auth.jwt.keystorePath_

Default value: `""`

Path to JKS keystore when _PRIVATE\_KEY\_JWT_ is used

_auth.oidc.rp.auth.jwt.alias_

Default value: `""`

Alias for key in keystore when _PRIVATE\_KEY\_JWT_ is used

_auth.oidc.rp.auth.jwt.keystorePassword_

Default value: `""`

Keystore password when _PRIVATE\_KEY\_JWT_ is used, needs to be Encrypted by MediationZone.

_auth.oidc.rp.auth.jwt.keyPassword_

Default value: ""

Key password when _PRIVATE\_KEY\_JWT_ is used, needs to be Encrypted by MediationZone.

_auth.oidc.rp.scopes_

Default value: ""

Optional additional scopes. Default scopes are openid, profile, and email.

_auth.oidc.rp.claims.username_

Default value: ""

Claim to use as the user name, if not specify _sub_ will be used. This value should be unique. 

_auth.oidc.rp.auth.jwt.keyId_

Default value: ""

Optional Key ID for JWT header when _PRIVATE\_KEY\_JWT_ is used

_auth.oidc.rp.group.syncDisabled_

Default value false.

When the value is set to true, the group synchronization from the Identity Provider is disabled, and the groups are set manually on each SSO User.

_auth.oidc.rp.group.default_

Default value ""

When Group Sync is disabled, the value of this property will be assigned to the user's default group when the user **logs in for the first time**.

_auth.oidc.rp.multigroupsync.defaultGroup_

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

_cts.source.systems_

This parameter (of type list) is valid only for integrations with SAP CTS+. It enables you to restrict the source systems from which exports (regular configuration and Workflow Package)can originate. If the parameter is left empty, exports from any system will be allowed.

**Things to note:**

*   This parameter is only effective when an import is triggered via the CTS+ API. Imports initiated through the System Import UI or the command line interface are not impacted.
    
*   The value of this parameter must exactly match the value specified in the `mz.name` system parameter of the source system. (`mz.name` can be changed at any time in the source system but changes will only take effect after the system is restarted. `mz.name` corresponds to `mzexport.mz.name` in an export file. This parameter is used to determine if an import should be permitted)
    

**Example - System Parameter use**

_mail.smtp.ssl.protocols_

Default value: "TLSv1.2"

Specifies the SSL protocols that will be enabled for SSL connections. The property value is a whitespace separated list of tokens, with possible values "TLSv1, TLSv1.1, TLSv1.2, TLSv1.3".  
TLSv1 is not recommended.

_mz.codeserver.saveStateInterval_

Default value: `10`

Whenever an update to the Codeserver state is made, such as when saving a workflow with a change in its APL code, the Codeserver state will have to be saved. Using this property allows you to set the minimum interval (in seconds)for how often the Codeserver saves its state to the disk. 

_mz.crypto.hash.algorithm_

Default value: SHA-256

This property is to use the crypto algorithm for hashing data, for example, files.

_mz.crypto.key.crypt_

Default value: AES

This property is to use the crypto algorithm to encrypt and decrypt sensitive data within communications, for example, passwords.

The value can be set to AES/GCM/NoPadding for a higher level of security.

note4c1b6542-8694-415d-a558-b76f1a21beef

**Note!**

If you have set the value to AES/GCM/NoPadding, and you try to decrypt data, and it does not succeed on the first attempt, the property value reverts to AES.

**Note!**

If you have set the value to AES/GCM/NoPadding, and you try to decrypt data, and it does not succeed on the first attempt, the property value reverts to AES.

_mz.crypto.key.stream_

Default value: PBKDF2WithHmacSHA256

This property is to encrypt configurations when you have a user password for the encryption.

The value can be set to **PBEWithMD5AndDES**.

note2fa4cb96-a9dd-403f-af48-4a6f4db0ce95

**Note!**

 If the decryption fails when using the selected algorithm, it will try to use the other algorithm.

**Note!**

 If the decryption fails when using the selected algorithm, it will try to use the other algorithm.

_mz.cryptoservice.keystore.path_

Default value: `""`

This property specifies the full path to the crypto service keystore file. This keystore file is used for encrypting/decrypting passwords with specific keys stored in the keystore, and needs to be of JCEKS type. See the JDK product documentation for further information about using keytool in different scenarios. See also the sections describing the `mzsh encryptpassword` in the [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352118639](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352118639) for further information.

_mz.cryptoservice.keystore.password_

Default value: `""`

This property specifies the password for the crypto service keystore file specified by the _mz.cryptoservice.keystore.path_ property. This keystore is used for encrypting/decrypting passwords with specific keys stored in the keystore. See the sections describing the mzsh encryptpassword in the [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352118639](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352118639) for further information.

_mz.database.profile.validation.skip_

Default value: `false`

Set this property to `true` if you want to bypass the remote database validation in the Database profile. Validation requires that the configured database, tables and columns are available, and if they are unavailable when the validation is performed, the configuration and all its dependents can be marked as invalid. You can set this property if you require to validate your configuration when, or in an environment where, the database or its tables are unavailable.

_mz.desktop.accelerators_

Default value: `"/path/to/accelerators.properties"`

Set this property with the default value to set your own key bindings. You require to unpack a properties file from `devkit.jar`, and go to `com/digitalroute/devkit/ui/accelerators/accelerators.properties`. Save the `accelerators.properties` file to disk, and set this property to enable the `accelerators.properties` file.

_mz.dynamicconnections_

Default value: `true`

This property specifies if the pico instances for Desktop, mzsh, and Service Contexts must be registered on pico hosts for access:

`true` - Instances always have access.

`false` - Instances must be registered on pico hosts for access.

_mz.httpd.security.disabled.cipher_

Default value: "`^.*_anon_.*$, ^SSL_.*$, ^(.*(3DES)).*$, ^.*_DHE_.*$`"

This property allows you to use regex to manually disable the Java security cipher suite when using any picos to connect to the Platform with SSL enabled. This property is used when the Platform uses a different Java version than the rest of the picos. As there may be differences in the security ciphers between versions, the property aims to disable these ciphers to allow the picos to communicate with the Platform.

_mz.httpd.security.redirect_

Default value: `false`

If TLS is enabled and this property is set to `true`, any attempt to access the webserver using HTTP will cause a redirect to HTTPS. The default behavior is just to return an error.

_mz.javac.source_

Default value: `"default"`  
If the compilation of the system is slow after you import a new configuration, set this property to determine the javac version to be used. The possible values are 7, 8 or default. Setting this value to "7" may improve the compilation time.

_mz.license.file_

Default value: `$MZ_HOME/etc`

This property specifies the directory that contains the installation license file, i.e. `mz.license`.

_mz.mailserver_

Default value: `""`

This property specifies the name or IP address of the mail server to be used for event generated e-mails.

note58d51e65-fac6-489b-abca-4dc2a41da79d

**Note!**

The use of this property has been deprecated and will removed in future releases. Use the property `mz.mailserver.host` instead.

**Note!**

The use of this property has been deprecated and will removed in future releases. Use the property `mz.mailserver.host` instead.

_mz.mailserver.auth_ 

Default value: `false`

Enables SMTP authentication.

note1adf6ccf-7ccb-4f43-9e06-3285849d4bd8

**Note!**

The use of this property has been deprecated and will removed in future releases. Use the property `mz.mailserver.auth.enabled` instead.

**Note!**

The use of this property has been deprecated and will removed in future releases. Use the property `mz.mailserver.auth.enabled` instead.

_mz.mailserver.auth.user_ 

Default value: `""`

Set the SMTP user to be used for login when having enabled SMTP authentication with the `mz.mailserver.auth` property.

_mz.mailserver.auth.enabled_

Default value: `false`

Set this property to true if you want to enable SMTP authentication. If set to `true`, you also need to add the properties `mz.mailserver.auth.user` and`mz.mailserver.auth.password`.

_mz.mailserver.host_

Default value: `""`

This property specifies the name or IP address of the mail server to be used for event generated e-mails.

_mz.mailserver.auth.password_ 

Default value: `""`

Set the encrypted password to be used for the SMTP user stated in the `mz.mailserver.auth.user` property when having enabled SMTP authentication with the`mz.mailserver.auth` property.

To encrypt the password, use the `mzsh encryptpassword` command, and enter the result in this field. See the Command Line user documentation for further information on how to use this command.

_mz.mailserver.port_

Default value: `25/587`

Use this property to configure which port you want to used for sending event generated e-mails. When the `mz.mailserver.auth` property is not used, i e set to `false`, the default value is `25`. When the `mz.mailserver.auth` is set to `true`, the default value is `587`. 

_mz.notifier.mailfrom_

Default value: `""`

This property specifies the sending  e-mail address to be used for event generated e-mails. You must enter an e-mail address for an event notification to be sent by e-mail.

_mz.picostorage.usecache_  

Default value: `true`

This property enables the cache during a system import.

_mz.platform.extref.ttl_

Default value: 5

Use this property to configure a cache for the external references by entering the number of seconds you want the cache to live. If you require to disable the cache, for example in a development enviroment, set the value to 0.

_mz.platform.s3.extref.ttl_

Default value: 5

Use this property to configure a cache for the external references stored on an S3 Container by entering the number of seconds you want the cache to live. This will only work when you have S3 Properties File selected in your external reference profile. If you require to disable the cache, for example in a development environment, set the value to 0.

_mz.platform.wf.max.concurrent.starts_

This property decides how many workflows that can start loading at the same time. No limit is set for actual running workflows.

**Warning!**

Only change the property if support has  expressly recommended it. It is normally not recommend to change this property since it can introduce some instability.

_mz.platform.wf.threadpool_

Default value: 10

This is a platform property that controls the number of threads used for the thread pool used by the workflow and group servers.

If you have a very large batch system with a lot of scheduling and workflows that are starting and stopping frequently,  this property might need to be increased to get more threads.

_mz.security.user.restricted.login_

Default value: false

Use this property to restrict user login to one instance for each interface type, i e Desktop and Command Line Tool mzsh.

_mz.servicehost.port.range_

This property determines the port range used by services. The system will bind to ports in the provided ranges. The values must not overlap with the ports used by SCs that are running on the same host.

_mz.servicehost.natures_

This property contains one or more service specific identifiers that sets behaviors, that are required by services that run on the Platform.

_mz.statistics.collect.all_

Default value: `true`  
This property enables or disables collection of all statistics on the Platform. When you set this property to `false`, it overrides `mz.statistics.collect.pico` and `mz.statistics.collect.workflow`.

_mz.statistics.collect.pico_

Default value: `true`  
This property enables or disables collection of pico statistics on the Platform.

_mz.statistics.collect.workflow_

Default value: `true`  
This property enables or disables collection of workflow statistics on the Platform.

_mz.subfolder.enabled_

Default value: false

This property determines if the `subfolder` feature in Desktop is enabled or disabled. If you want to enable the subfolder feature in Desktop, set the value to `true`.

_mz.subfolder.separator_

Default value: `"_"`

This property determines the separator you can use when naming folders in the Desktop so that the `subfolder` feature is enabled. The valid values are `"-"` or `"_"`.

_mz.systemlog.maxresults_

Default value: `500000`

This property determines the maximum number of search results when you run a search in the System Log.

_mz.ultra.bitfield.codec_

Default value: "false"

This property selects the implementation that is to be used for ultra _bit\_block_. If set to “true”, the newly selected implementation will be used. Values that are not set using this property will use the old implementation.

_mz.ultra.xml.handle\_as\_string_

Default value: ""

If you want to set any XML data type to be converted into string, you must set the value of this property to the data type you intend to convert. For example, if you wish to have all decimal data type be handled as string, set the value of this property to `decimal`.

For further information on XML schema support, see XML Schema Support.

_mz.ultra.xml.restrictions_

Default value: off

If you want to use XML union element type, you must enable this property `.`  If you want to use unions and restrictions inside unions, set this property to  `union` . If you want to use restrictions everywhere, including inside union type, set this property to  `on` . For further information on XML schema support, see XML Schema Support.

_mz.use.date.timezone_

Default value: `false`

Setting this property to `true` will instruct the system to use the attached time zone when SQL input originates from a date object.

In most cases, the property should be set in the pico configuration of ECs . However, in case of audit processing, the property should also be set in the pico configuration of the Platform.

Note that if the `mz.use.date.timezone` property is used for setting dates with another time zone, there will be no way of keeping track of the actual time zone in the database, and you may have to manually convert the date during selection. To keep track of the time zone in an Oracle database, use the data type TIMESTAMP WITH TIME ZONE.

_mz.user.emergency.unlock_

Default value: `""`

Setting this property with an encrypted password will change the mzadmin password at platform startup.

For information about how to reset the mzadmin password, see Resetting the mzadmin Password.

note28830fd8-53aa-4be0-8a5d-a0cd461d794d

**Note!**

This property should always be removed when not being used. Otherwise the mzadmin password will be reset at every platform startup.

**Note!**

This property should always be removed when not being used. Otherwise the mzadmin password will be reset at every platform startup.

_mz.use.prefixfilter_

Default value: `false`

If you add this property with the value `true`, files or configurations with more than one underscore at the beginning of the name are not visible from the Desktop after you restart the Platform.

_mz.webserver.host_

Default value: Taken from the common property `pico.rcp.server.host`.

This is the host IP address or hostname used to communicate with the Platform Web Interface.

_mz.webserver.port_

Default value: `9000`

This is the port used to communicate with the Platform Web Interface.

note94bf14bf-31f4-4676-a8ab-7859a870f6d2

**Note!**

This is the port that you use to launch the Desktop.

**Note!**

This is the port that you use to launch the Desktop.

mz.webserver.strict.host.validation

Default value: `false`

Add this property and set it to true if you want to enable string host validation in the Platform web server. If this is enabled, all HTTP requests will be rejected if they have a Host header that does not match a known address of the Platform web server. Ie a name or address resolving to the server or a name declared in the _mz.webserver.valid.hosts_ property

mz.webserver.valid.hosts

This optional property is a comma-separated list of host names. If set, any hostname in the list will be considered valid when strict host validation has been enabled through the _mz.webserver.strict.host.validation_ property.

mz.webserver.invalid.hosts

This optional property is a comma-separated list of host names. If set, any hostname specified will always fail validation when strict host validation has been enabled through the _mz.webserver.strict.host.validation_ property.

_pico.rcp.tls.keystore_

Default value: `""`

Set this property to enable the system to use TLS for all RCP connections that are not from the local host. If this property is not set, TLS will not be used at all.

_pico.tmpdir_

Default value: `MZ_HOME/tmp`

This property specifies the pico temp directory you want the Platform to use.

_snmp.trap.format.b_

Default value: `""`

Add this property and set it to true if you want to activate the new format for SNMP events corresponding to the latest MIB definitions. If this property is not included, or if it is set to false, the previous invalid format will apply, which may be useful for backwards compatibility reasons.

Database Properties
-------------------

**Property**

**Description**

_max.cached.prepared.statements_

Default value: `15`

If you want to change the number of preparedStatements that are cached between connections, you can use this property to specify a different number than the default.

_connectionpool.strict.pool.size_

 Default value: `false`

If you enable this property, the database pool enables the Blocking Queue implementation where there is a strict restriction to the maximum number of connections.

note7c2988ee-c83b-4c48-919e-996652544884

**Note!**

When the property is set to _false_, then the database connection pool will create additional temporary connections. When the pool is full, these connections are closed as soon as the workflow thread returns the connection to the pool.

**Note!**

When the property is set to _false_, then the database connection pool will create additional temporary connections. When the pool is full, these connections are closed as soon as the workflow thread returns the connection to the pool.

This property is general for all supported databases. If enabled, the connection pool has a strict maximum limit. The maximum limit can be set in the Database profile agent's **Properties** tab. For more information on this tab, see Database Profile.

_connectionpool.wait.timeout.milliseconds_

Default value: `5000`

note43c4135e-4dc4-4932-b66b-737c1bf7b06f

**Note!**

This property can only be used if the _connectionpool.strict.pool.size_ property is set to `true`.

**Note!**

This property can only be used if the _connectionpool.strict.pool.size_ property is set to `true`.

This property is used to configure the amount of time a thread should remain in the  blocked queue until it tries for a new connection. If a connection is made available before this time, the thread's waiting time is interrupted.

Enhanced User Security Platform Properties
------------------------------------------

The properties below are applicable when the property `mz.security.user.control.enabled` is set to `true` in the Platform:

**Property**

**Description**

_mz.security.user.control.enabled_

Default value: `true`

This property enables or disables enhanced user security. If set to `true`, several rules regarding the passwords apply as soon as the platform is restarted. For information about enhanced user security, see Enhanced User Security.

All users are required to change the password during their first login after this property has set to `true`. If an administrator user should reset a user's password, the user must also change it when they login.

_mz.security.max.password.age.enabled_

Default value: `false`

Enables or disables the password expiration check.  

If the `mz.security.user.control.enabled` and `mz.security.max.password.age.enabled` properties are set to true, the user is required to change the password every certain number of days that is set in the`mz.security.max.password.age.admin` and `mz.security.max.password.age.user` properties_._

_mz.security.max.password.age.admin_

Default value: `30`

This property specifies the maximum password age for administrator users in days.

Please refer  `mz.security.max.password.age.enabled` column.

_mz.security.max.password.age.user_

Default value: `90`

This property specifies the maximum password age for users in days.

Please refer `mz.security.max.password.age.enabled` column.

_mz.security.max.password.history_

Default value: `12`

This property specifies how many passwords back that are required to be unique before reusing an old password.

_mz.security.user.control.password.numcaps.count_

Default value: `1`

The minimum number of upper case characters or number of numerical characters, in a password.

_mz.security.user.control.password.numcaps.message_

Default value: The password needs at least one capital letter or a number in it.

The message to be displayed for the user when they have not met the condition for the minimum number of upper case or numerical characters in the password.

_mz.security.user.control.password.numcaps.pattern_

Default value: `[A-Z0-9]`

The pattern of the permitted values in regular expression. The password will be matched to the pattern to determine if the condition is met.

_mz.security.user.control.password.length.count_

Default value: `8`

The minimum total number of characters in a password.

_mz.security.user.control.password.length.message_

Default value: `The password needs to be at least 8 characters.`

The message to be displayed for the user when they have not met the condition for the minimum length of the password.

_mz.security.user.control.password.lowercase.count_

Default value: `""`

The minimum total number of lowercase characters in a password.

_mz.security.user.control.password.uppercase.count_

Default value: `""`

The minimum total number of uppercase characters in a password.

_mz.security.user.control.password.number.count_

Default value: `""`

The minimum total number of numeric characters in a password.

_mz.security.user.control.password.special.count_

Default value: `1`

The minimum number of special characters, in a password.

_mz.security.user.control.password.special.message_

Default value: `The password needs to contain at least 1 special character(s).`

The message to be displayed for the user when they have not met the condition for the minimum number of special characters in the password.

_mz.security.user.control.password.special.pattern_

Default value: `[\\W_]`

The pattern of the permitted values in regular expression. The password will be matched to the pattern to determine if the condition is met.

_mz.security.user.control.password.repetition.message_

Default value: `The password contains too many consecutive identical characters.`

The message to be displayed for the user when they have not met the condition for the password having the least amount of multiple repeated characters in a sequence.

_mz.security.user.control.password.username.message_

Default value: `The username may not be a part of the password.`

The message to be displayed for the user when they have the username contained within the password.

_mz.security.user.control.password.history.message_

Default value: The password may not be a recently used password.

The message to be displayed for the user when they are reusing a password that they have used before.

_mz.security.user.control.password.extra.count_

Default value: `""`

The minimum number of characters for the extra user policy.

_mz.security.user.control.password.extra.message_

Default value: `""`

The message to be displayed for the user when they did not meet the requirements of the extra user policy.

_mz.security.user.control.password.extra.pattern_

Default value: `""`

The pattern of the permitted values. The password will be matched to the pattern to determine if the condition is met.

_mz.security.user.control.password.extra.type_

Default value: `""`

The type that determines what the extra pattern will be. The value of this property can be set to regexp or none. Setting it to regexp ensures that the pattern has to conform to regular expressions.

_mz.user.account.change.password.limit_

Default value: false

Setting this property to `true` will limit the password change to only once per day.

This property does not restrict users from the Administrator Group.

_mz.user.account.inactivity_

Default value: false

Setting this property to `true` will disable user accounts with inactivity exceeding 90 days. However, system accounts (admin accounts) are not affected by this.

Proxy properties
----------------

These properties apply when configuring a proxy.

**Property**

**Description**

_http.proxyHost_

The proxy host that routes HTTP traffic

_http.proxyPort_

The proxy port for routing HTTP traffic. Default value: 80

_http.proxyUser_

The username, if Basic Authentication is required for proxy handling HTTP traffic

_http.proxyPassword_

The password, if Basic authentication is required for proxy handling HTTP traffic. The password can be plain-text or encrypted using the _mzsh encryptpassword <password>_ command.

_https.proxyHost_

The proxy host that routes HTTPS traffic

_https.proxyPort_

The proxy port for routing HTTPS traffic. Default value: 443

_https.proxyUser_

The username, if Basic Authentication is required for proxy handling HTTPS traffic

_https.proxyPassword_

The password, if Basic authentication is required for proxy handling HTTPS traffic. The password can be plain-text or encrypted using the _mzsh encryptpassword <password>_ command.

_http.nonProxyHosts_

Indicates the hosts that should be accessed without going through the proxy. Typically, this defines internal hosts. The value of this property is a list of hosts, separated by the '|' character. Additionally, the wildcard character '\*' can be used for pattern matching.

For example, http.nonProxyHosts="\*.[http://foo.com](http://foo.com) |localhost" will indicate that every host in the [http://foo.com](http://foo.com) domain and the localhost should be accessed directly even when a proxy server is already specified.