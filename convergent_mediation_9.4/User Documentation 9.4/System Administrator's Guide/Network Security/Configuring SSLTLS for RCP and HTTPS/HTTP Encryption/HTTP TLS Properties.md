Below are the properties you need to set to enable one-way SSL on HTTP in MediationZone. Refer to Enable One-way SSL On HTTP for the full steps.

You can do a  `mzsh topo open container` to view the platform container.conf.

Quotes and double quotes surrounding the target path and property names are required for some properties to prevent overwriting. For further information, see Working with STR.

### mz.httpd.security

This property is set to `true` (default value is `false`) to enable encryption.

Example value in container.conf:

To set this property manually, run this command:

text/val:common."mz.httpd.security"' true\]\]>

Example command:

### mz.httpd.security.keystore

This property is to set the keystore file path. If this property is not set, TLS will not be used. 

Example value in container.conf:

To set this property manually, run this command:

text/val:common."mz.httpd.security.keystore"' \]\]>

Example command:

text

Note: Full Path to the keystore file is required.

### mz.httpd.security.keystore.password

Use this property to set the keystore password, which is the password we entered while creating keystore.

Example value in container.conf:

To set this property manually, run this command:

text/val:common."mz.httpd.security.keystore.password"' \\ \`mzsh encryptpassword \`\]\]>

Example command:

text

### mz.httpd.security.key.password

Use this property to set the password for the key, as chosen in `keytool`. By default, this is the same as the keystore password. (This is the default for `keytool`).

Example value in container.conf:

To set this property manually, run this command:

text/val:common.mz.httpd.security.key.password \\ \`mzsh encryptpassword \`\]\]>

Example command:

text