If you prefer to use the Platform Container Keystore for all remote picos, follow these steps.

### Execution Context

1.  Copy the keystore file that was created in Enable One-way SSL On RCP from the Platform Container to each of the Execution Containers. Place it in Execution Container `$MZ_HOME/keys`.
    
2.  Retrieve the properties keystore path, passwords and alias from Platform Container.
    

**Commands retrieving the values from the Platform Container**

/val:common.pico.rcp.tls.keystore $ mzsh topo get --format data-only topo://container:/val:common.pico.rcp.tls.keystore.password $ mzsh topo get --format data-only topo://container:/val:common.pico.rcp.tls.key.password\]\]>

If aliases are used in the keystore, you can use this for retrieving the value of the alias used by the platform certificate.

/val:common.pico.rcp.tls.keystore.alias\]\]>

3.  Set these same properties in each Execution Container. Keystore passwords and alias should be same values as for the Platform Container.
    

**Commands configuring keystore properties**

/obj:common.pico.rcp.tls' \\ '{ keystore= }' $ mzsh topo set 'topo://container:/val:common."pico.rcp.tls.keystore.password"' \\ $ mzsh topo set 'topo://container:/val:common."pico.rcp.tls.key.password"' \\ \]\]>

If aliases are used in the keystore, you can use this to configure the value of the alias.

/val:common."pico.rcp.tls.keystore.alias"' \\ \]\]>

Example,

Run `mzsh topo open container` to see the property:

4.  In Platform Container, enable client authentication by setting the property `pico.rcp.tls.require_clientauth` to `true`.
    

/val:common.pico.rcp.tls.require\_clientauth true\]\]>

Run `mzsh topo open container` to see the property:

5.  Restart the Platform, followed by restarting the remote EC and desktop UI.
    

### Legacy Desktop

1.  Copy the keystore file that was created in Enable One-way SSL On RCP from the Platform Container to each of the desktop launcher client machine.
    
2.  When attempting to log in to the platform, the desktop launcher will display a window stating, 'Instance requires client authentication and no client key is available. Import Client Key?'.
    

3.  Click Yes and browse to the keystore file location.
    
4.  After clicking OK, you need to enter the keystore password.