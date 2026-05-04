If the password for mzadmin is lost, it can either be changed by another user belonging to the Administration group or be set according to the following procedure:

1.  Add a Platform property for setting the password for mzadmin.
    
    textEclipse/pico:platform/val:config.properties.mz.user.emergency.unlock \\ \`mzsh encryptpassword \`\]\]>
    
      
    
2.  Restart the Platform:
    
    textEclipse
    
      
    

When the platform is restarted, the password for mzadmin is reset.

Note!

Remember to remove the property mz.user.emergency.unlock, or the password will be reset at every restart of the platform.

textEclipse/pico:platform/val:config.properties.mz.user.emergency.unlock\]\]>