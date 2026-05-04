This section describes the properties related to the Desktop that you can set in the STR. 

A subset of the properties below are explicitly set in the file `default.conf` during installation. This file must not be updated. If you want to set or override properties, you should update `client.conf` instead.

**Properties**

_mz.httpd.security.redirect_

Default value: `false`

If TLS is enabled and this property is set to `true`, any attempt to access the webserver using HTTP will cause a redirect to HTTPS. The default behavior is just to return an error.

_mz.gui.udreditor.limit_

Default value: `yes`

This property can be used to support decoding of files that are larger than 3MB. When set to `yes` the UDR File Editor will only read up to 3MB and then stop, when set to `no` the UDR File Editor will continue to read until the end of the file is reached.

_ui.webserver.port_

Default value: `9001`

This property can be used to set the port used by the webserver.

_ui.webserver.host_

Default value: `0.0.0.0`

This property can be used to control which host/IP that the server should bind on. For example if you have multiple network interfaces on the server, you can choose to just open the desktop on one of them.

_ui.webserver.strict.host.validation_

Default value: `false`

Add this property and set it to true if you want to enable string host validation in the desktop webserver. If this is enabled, all HTTP requests will be rejected if they have a Host header that does not match a known address of the desktop server. Ie a name or address resolving to the server or a name declared in the _ui.webserver.valid.hosts_ property

_ui.webserver.valid.hosts_

This optional property is a comma-separated list of host names. If set, any hostname in the list will be considered valid when strict host validation has been enabled through the _ui.webserver.strict.host.validation_ property.

_ui.webserver.invalid.hosts_

This optional property is a comma-separated list of host names. If set, any hostname specified will always fail validation when strict host validation has been enabled through the _ui.webserver.strict.host.validation_ property.