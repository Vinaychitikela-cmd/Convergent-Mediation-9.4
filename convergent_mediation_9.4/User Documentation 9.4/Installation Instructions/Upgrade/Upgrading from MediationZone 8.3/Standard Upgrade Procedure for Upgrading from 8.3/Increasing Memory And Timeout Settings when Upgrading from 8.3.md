Before upgrading, the memory and timeout settings for Pico need to be temporarily increased. This helps prevent an Out of Memory (OOM) error (`java.lang.OutOfMemoryError: Metaspace`) during the upgrade process. Once the upgrade is complete, these settings can be reverted to their original values.

**Caution!**

The recommended memory settings provided in this document are general guidelines. The actual memory configuration should be determined based on the available RAM in your environment to ensure optimal performance and stability.

Configuration Changes
---------------------

Below are the parameters that need to be updated along with their recommended values:

36falsedisclisttrue

### Increase `pico.startup.timeout` in `platform.conf`

**Recommended Value:** `600` seconds (10 minutes)

**Steps:**

1.  Open the `platform.conf` file using the following command:
    
2.  Edit the property value to:
    

### Increase `maxMetaspace` and `xmx` in `platform.conf`

**Recommended Values:**

*   `maxMetaspace`: `<Add 100% to original value>`
    
*   `xmx`: `<Add 50% to original value>`
    

**Steps:**

1.  Use the `topo` command to set the `maxMetaspace` and `xmx` properties.
    
2.  Replace `<container-name>` and `<pico-name>` with the appropriate values for your environment.
    
3.  Run the following command:
    
    /pico:/obj:config.jvmargs ' { maxMetaspace=\[ "-XX:MaxMetaspaceSize=512M" \] xms=\[ "-Xms4G" \] xmx=\[ "-Xmx8G" \] }'\]\]>

### Verify JVM Arguments

After applying the changes, you can verify the updated JVM arguments using:

wide1800

### Restart Platform

Once the changes have been made, restart the platform.

wide1800