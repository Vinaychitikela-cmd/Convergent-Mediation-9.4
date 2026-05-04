Below are the properties you need to set to enable one-way SSL or two-way SSL on RCP in MediationZone. Refer to Enable One-way SSL On RCP or Enable Two-way SSL On RCP for the full steps.

You can do a  `mzsh topo open container` to view the platform container.conf.

Quotes and double quotes surrounding the target path and property names are required for some properties to prevent overwriting. For further information, see Working with STR.

### pico.rcp.tls.keystore

This property is to set the keystore file path. If this property is not set, TLS will not be used. 

Example value in container.conf:

To set this property manually, run this command:

text/val:common."pico.rcp.tls.keystore"' \]\]>

Example command:

text

Note: Full Path to the keystore file is required.

### pico.rcp.tls.keystore.alias

Use this property if the keystore contains multiple private keys. RCP will prefer to use the key with this keystore alias. If it is not set and the keystore contains more than one private key, it is undefined which key is used.

Example value in container.conf:

To set this property manually, run this command:

text/val:common."pico.rcp.tls.keystore.alias"' \]\]>

Example command:

text

### pico.rcp.tls.keystore.password

Use this property to set the keystore password, which is the password we entered while creating keystore.

Example value in container.conf:

To set this property manually, run this command:

text/val:common."pico.rcp.tls.keystore.password"' \\  \`mzsh encryptpassword \`\]\]>

Example command:

text

### pico.rcp.tls.key.password

Use this property to set password for the key, as chosen in `keytool`. By default this is the same as the keystore password. (This is the default for `keytool`). 

Example value in container.conf:

To set this property manually, run this command:

text/val:common."pico.rcp.tls.key.password"' \\  \`mzsh encryptpassword \`\]\]>

Example command:

text

### pico.rcp.tls.require\_clientauth

This property is used if client authentication (two-way authentication) is required. The default value is `false`. Refer Enable Two-way SSL On RCP

text/val:common."pico.rcp.tls.require.clientauth"' true\]\]>

Example command:

text