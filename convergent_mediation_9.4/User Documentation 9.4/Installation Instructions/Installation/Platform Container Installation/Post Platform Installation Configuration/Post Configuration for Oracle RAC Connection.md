The following steps are applicable when using Oracle RAC: 

1.  Set the JDBC URL property `mz.jdbc.url`.
    
    /pico:platform/val:config.properties.mz.jdbc.url \\ ""\]\]>
    
    Example - JDBC connection string
    
2.  In order for Fast Connection Failover, FCF, to work, the ONS must be configured in the database as well as in MediationZone. This is done by setting the property `mz.jdbc.oracle.ons` in the platform configuration properties. This property should contain the information found in the ONS configuration file `ORACLE_HOME/opmn/conf/ons.config`.
    
    The ONS string in the property must at least specify the node's ONS configuration attribute, that is, the host:port pairs preceded by the text "node=" and separated by a comma (,). The hosts and ports denote the remote ONS daemons available on the Oracle RAC nodes.
    
    /pico:platform/val:config.properties.mz.jdbc.oracle.ons \\ ""\]\]>
    
    Example - Setting mz.jdbc.oracle.ons
    
3.  Restart the platform to make the changes take effect.