If you want to ensure that a specific IP address is used for the Radius Server agent, you must set the property `mz.radius.server.host` in the execution container:

/pico:/val:config.properties.mz.radius.server.host \]\]>

For this change to take effect, you must restart the EC after setting this property.

If this property is not set, the agent will listen on the host set in the property `pico.rcp.server.host` in the `container.conf`.

If the property `pico.rcp.server.host` is not set in the `container.conf`, the agent listens on all interfaces.