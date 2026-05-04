The final step in the Platform Container installation must be executed as the mzadmin UNIX user. The following command session sets up the directory structure and installs all the software. The _**release content directory**_ is the working directory for the installation.

To install the software:

1.  Enter the release content directory:
    
    /\]\]>
2.  Pre-installation validations are performed to verify the environment and configuration, ensuring a seamless installation experience.  
    The following is validated:
    
    *   install.xml parameters
        
    *   mzadmin password
        
    *   db owner password
        
    *   db parameters
        
    *   check if MZDB tables exist in the platform database. If true, a validation error is returned
        
    *   check that new version is not older than installed version  
          
        To perform validation without starting the installation, run the following command:
        
    
3.  Run the following command to initiate the installation process:
    
    The Platform is automatically started and shut down during the installation.
    

note

**Note!**

 If the Platform failed to start, check the `platform.log` file in `$MZ_HOME/log` for details.

**Note!**

 If the Platform failed to start, check the `platform.log` file in `$MZ_HOME/log` for details.

4.  If validation fails but you choose to proceed, you can run the following command:
    

**Caution!**

You can choose to skip validation, but be aware that this bypasses checks for potential issues in your environment and configuration. If there are undetected problems, the installation may fail or cause unexpected behavior. Proceed with caution and ensure you have backups before continuing.

5.  Start the Platform:
    

The installation of the Platform Container is now complete.