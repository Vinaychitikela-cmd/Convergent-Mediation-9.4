This document contains the steps to set up the SAP JCo library's jar file in Platform and Execution Container. 

note**Note!**

If the `common/lib/native` directory does not exist in your MZ\_HOME, you can create the directory before running the command in **Step 2**. **Note!**

If the `common/lib/native` directory does not exist in your MZ\_HOME, you can create the directory before running the command in **Step 2**. 

To be able to use the SAP RFC profile and processing agent:

1.  Extract the SAP JCo library binaries:
    
    .tgz\]\]>
2.  Add the extracted file `sapjco3.jar` to the classpath for the jar files for the relevant EC and the Platform. In the example below, the SAP jar files are located in `MZ_HOME/3pp.` The configuration includes the jar files required to use any of the SAP CC agents, and the Platform database is Derby.  
    Ensure that you include existing paths, so that they are not overwritten.
    
    /pico:/obj:config.classpath $ mzsh topo get topo://container:/pico:platform/obj:config.classpath\]\]>
3.  Create a jni folder in the MZ\_HOME directory in both the Platform and Execution Container. Place the libsapjco3.so file in both the `MZ_HOME/jni` directories.
    
4.  Add the `MZ_HOME/jni` directory as an additional library file along with `MZ_HOME/common/lib/native` using the following topo command.
    

**Example - Setting classpath**

EC (ec1):

Platform: