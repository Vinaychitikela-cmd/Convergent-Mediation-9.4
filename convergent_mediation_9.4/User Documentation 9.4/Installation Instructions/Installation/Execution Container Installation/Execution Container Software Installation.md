The final step in the Execution Container installation must be executed as the mzadmin UNIX user. The following command session sets up the directory structure and installs all the software. The _**release content directory**_ is the working directory for the installation.

To install the software:

1.  Enter the _**release content directory**_:
    
    text/\]\]>
2.  Pre-installation validations are performed to verify the environment and configuration, ensuring a seamless installation experience.  
    The following is validated:
    
    *   install.xml parameters
        
    *   mzadmin password
        
    *   db owner password
        
    *   db parameters
        
    *   check that new version is not older than installed version  
          
        To perform validation without starting the installation, run the following command:
        
    
3.  Run the following command to initiate the installation process.
    
4.  If validation fails but you choose to proceed, you can run the following command.
    

**Caution!**

You can choose to skip validation, but be aware that this bypasses checks for potential issues in your environment and configuration. If there are undetected problems, the installation may fail or cause unexpected behavior. Proceed with caution and ensure you have backups before continuing.

5.  If the Platform was running during the installation, the Execution Container is registered in STR. You can register the container manually by using the command:
    

The installation of the Execution Container is now complete.