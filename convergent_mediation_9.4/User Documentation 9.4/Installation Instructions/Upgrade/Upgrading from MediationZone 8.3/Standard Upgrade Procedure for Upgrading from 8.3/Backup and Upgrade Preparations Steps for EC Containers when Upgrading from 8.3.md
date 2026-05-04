Before starting the upgrade, ensure the following preparations are made:

1.  Make a backup.
    
    1.  Backup of MZ\_HOME (Essential for Rollback):  
        To create a backup of your MZ\_HOME, use the following command:
        
        mv mzhome\_backup.tgz \]\]>
    2.  Backup of runtime data on file:  
        Backup files of features that use files as back-end (Aggregation, Inter Workflow, Duplicate File Detection, Duplicate UDR Detection, Error Correction System).
        
        tar -zcvf .tgz
        
        mv .tgz \]\]>
        
2.  Ensure Java compatibility.
    
    1.  If your MediationZone version is 8.3 or lower and uses Java 8, install either Oracle JDK 17 or OpenJDK 17 on the servers hosting the Platform Container and Execution Containers.
        
    2.  To check the MediationZone version: Click the Help button and select About.
        
3.  Verify system requirements.
    
    1.  Ensure that the operating system, databases and other third party product(s) meet the System Requirements.
        
    2.  If an upgrade is required for the OS, database or other third party product(s); complete it before upgrading MediationZone.
        
    3.  This must be done for all machines hosting the system.
        
4.  Set environment variables.
    

**Variable**

**Description**

MZ\_HOME

Specifies where the software is installed.

JAVA\_HOME

Specifies where the JDK is installed.

PATH

Must include `$JAVA_HOME/bin:$MZ_HOME/bin`.

**Example - Setting environment variables**

5.  Prepare the staging directory.
    
    1.  Create a dedicated directory for unpacking this and future releases (referred to as the staging directory).
        
    2.  Ensure it is separate from the MZ\_HOME directory.
        
6.  Move and extract the installer.
    
    1.  Move the installer `*.tgz` file from your release delivery into the staging directory.
        
    2.  Navigate to the staging directory and unpack the file using:
        
        .tgz\]\]>
    3.  After unpacking, a new directory is created within the staging directory, containing the software to be installed. In these instructions, this directory is referred to as the release content directory.
        
7.  Copy The MZ license file into the release content directory.
    
    \]\]>
8.  Prepare the installation.
    
    1.  Navigate to the release content directory and prepare the `install.xml` file by running the following command:
        
        ./setup.sh prepare\]\]>
    2.  The \*.mzp packages have now been extracted, and the `install.xml`has been extracted into the release content directory. The `install.xml` file will automatically be populated with information from your existing installation.
        
9.  Remove obsolete JVM arguments.
    
    1.  If the current installation includes obsolete JVM arguments that are no longer supported in Java 17, they should be removed, and the JVM arguments section should be updated with compatible options. Ensure the JVM arguments in Java 17 corresponds to the Java 8 JVM arguments. Check the [official Java documentation](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html) for details.
        
    2.  See the [Java 17 documentation](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html#obsolete-java-options) for details on ‘_Obsolete_’ and ‘_Removed_’ Java options since Java 8.
        
    3.  For JVM arguments configuration, see Managing Picos with Topo.
        
10.  HTTP Client functions with TLS encryption.
     
     1.  This step is required only if you are using MediationZone as an HTTP client to access secure URLs; that is, if you are using any of the following APL commands in your configuration:  
         `httpGetSecureURL`  
         `httpBinaryGetSecureURL`  
         `httpPostSecureURL`  
         `httpBinaryPostSecureURL`  
         `httpRequestSecureBasicAuth`  
         `httpRequestSecure`  
         This can be verified by doing a grep command in your export file. If none of the commands are present, this step can be skipped.
         
     2.  Check if any of the following properties are set in the MZ8.3 EC container configuration:
         
         Presence of the commands, but not the parameters, means that the default MZ Keystone ($MZ\_HOME/keys) and default Java Truststore ($JAVA\_HOME/lib/security) has been used. MZ9.0 and later no longer support the use of the default MZ Keystore and default Java Truststore. Therefore, these properties must be configured either before or after the upgrade.
         
     3.  Refer to TLS/SSL Encryption on how to do add configuration for the five parameters. Each EC that needs to run the APL commands must be configured