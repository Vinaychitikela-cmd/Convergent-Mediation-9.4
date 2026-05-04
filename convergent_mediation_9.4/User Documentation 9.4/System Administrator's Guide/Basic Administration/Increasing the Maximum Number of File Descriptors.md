You may need to increase the maximum number of file descriptors on a system with large configurations. The procedure below describes how to increase the limit on a Linux system.

INLINE

1.  Check the current limit:
    
    text
2.  Change the limit:
    
    text\]\]>
3.  The limit will be reset to the previous value if the host is rebooted. Add or update the following line in the file `/etc/sysctl.conf` to make the change permanent:
    
    text\]\]>