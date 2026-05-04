The relevant jar files required for the preparations must be obtained from the SAP CC server provider. The Core SDK jar files can be found in the SAP Convergent Charging Installation Materials.

SAP CC Core SDK Jar Files for Version 2023
------------------------------------------

The following jar files are required by SAP CC agents when using with SAP Convergent Charging server version 2023:

*   `common_message.jar`
    
*   `common_util.jar`
    
*   `core_chargingplan.jar`
    
*   `core_chargingprocess.jar`
    
*   `core_client.jar`
    
*   `jaxb-api-2.3.1.jar`
    
*   `jaxb-core-2.3.0.1.jar`
    
*   `jaxb-impl-2.3.8.jar`
    
*   `logging.jar`
    
*   `sap.com~tc~logging~java.jar`
    

note406d7ca8-96c1-49b1-99d9-d6e273465420

**Note!**

The version of SAP CC Core SDK client JAR files must match the version of your SAP CC core system (i.e., the back-end servers).

**Note!**

The version of SAP CC Core SDK client JAR files must match the version of your SAP CC core system (i.e., the back-end servers).

From the unpacked SAP Convergent Charging installer, the jar files can typically be found by navigating to the directory and unzipping the `core_sdk.zip` file located in `DATA_UNITS/<CC_VERSION>_TOOLS_CONTENT_UC_OSIND`.

**Example - Unzip core\_sdk.zip**

For the SAP Convergent Charging server patches, the JAR files can typically be found by unpacking the patch file for the SAP CC Core SDK software unit.

**Example - Unzip SAP CC Core SDK patch file**

**Example - Listing SAP CC Core SDK jar files**

The classpaths for the jar files are specified for each EC. In the example below, the SAP jar files are located in `MZ_HOME/3pp.`

notec38ad8d8-7d61-4e3e-9b5d-a790814bf6ed

**Note!**

Ensure that you include existing paths, so that they are not overwritten. Example command to get existing classpaths:

/pico:/obj:config.classpath\]\]>

**Note!**

Ensure that you include existing paths, so that they are not overwritten. Example command to get existing classpaths:

$ mzsh topo get topo://container:<container>/pico:<ec>/obj:config.classpath

**Example - Setting classpath**

/pico:/obj:config.classpath.jars ' \["lib/picostart.jar", "3pp/common\_message.jar", "3pp/common\_util.jar", "3pp/core\_chargingplan.jar", "3pp/core\_chargingprocess.jar", "3pp/core\_client.jar", "3pp/jaxb-api-2.3.1.jar", "3pp/jaxb-core-2.3.0.1.jar", "3pp/jaxb-impl-2.3.8.jar", "3pp/logging.jar", "3pp/sap.com~tc~logging~java.jar"\]'\]\]>

After the classpath has been set, you need to manually distribute the jar files so that they are in place when the EC is started.

You can then restart the EC to register the changes in the configuration above for the SAP CC agents.

Secure Communications via TLS
-----------------------------

The agent can be configured for secure communication via TLS. This requires a keystore to be created for each EC host. For more information about setting up secure communication, refer to SAP CC Secured Connection.

notea7180b65-c23b-44ce-8aab-efedcee511ec**Note!**

For SAP CC Online Agent, it is required to add the hostname information of the SAP Convergent Charging Core server Dispatcher Instance(s). This information is needed by the execution content server. The IP address needs to be explicitly mentioned. Refer to the SAP CC Online Agent Configuration page. **Note!**

For SAP CC Online Agent, it is required to add the hostname information of the SAP Convergent Charging Core server Dispatcher Instance(s). This information is needed by the execution content server. The IP address needs to be explicitly mentioned. Refer to the [SAP CC Online Agent Configuration](/wiki/spaces/MD94/pages/352145059/SAP+CC+Online+Agent+Configuration) page.