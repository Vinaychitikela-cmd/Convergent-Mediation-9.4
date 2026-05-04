During the upgrade process, always use the default application user, **mzadmin**, along with the correct password when prompted.

noteb1bcc0a6-867b-4dad-8fa6-a04b8815f07f

**Note!**

Ensure that the `install.type` value is set to `ec` only when upgrading the Execution Container.

These properties should be configured according to the platform container setup. For more information, refer to Execution Container Properties.

**Note!**

Ensure that the `install.type` value is set to `ec` only when upgrading the Execution Container.

These properties should be configured according to the platform container setup. For more information, refer to [Execution Container Properties](/wiki/spaces/MD94/pages/352136814/Execution+Container+Properties).

Upgrading the Execution Container
---------------------------------

To upgrade the Execution Container:

1.  Go to the Release Content Directory created during the extraction of the delivered `*.tgz` file in the Upgrade Preparation step.
    
2.  Execute the upgrade command.  
    upgrade-ec-upgrade-cmdtrue
    
3.  Monitor the upgrade progress.  
    upgrade-monitortrue
    
4.  Rollback in case of failure.  
    If the upgrade is aborted and a rollback is necessary, use the backups created during the Backup and Upgrade Preparations Steps for EC Containers when Upgrading from 8.3.
    
    1.  Delete the contents in $MZ\_HOME and copy the backup mzhome back to the $MZ\_HOME.
        
    2.  Kill all processes and restart EC/ECSAs.
        

Execution Container Post-Upgrade Steps
--------------------------------------

The ECSA from MZ 8.3 will be automatically converted to ECs while retaining the previous pico name. These ECs will have the same properties as the MZ8.3 ECSAs. Workflows assigned to these ECs will remain Stand Alone - hence behave the same as they did in ECSAs.

Restart ECs (in that container) by running the following command:

wide1800notea5912be6-2f7b-4448-91fb-baec3532911c

**Note!**

Each EC/ECSA will be generated as an EC group, using the same pico name as the EC group name and including the corresponding EC within the group.

**Note!**

Each EC/ECSA will be generated as an EC group, using the same pico name as the EC group name and including the corresponding EC within the group.