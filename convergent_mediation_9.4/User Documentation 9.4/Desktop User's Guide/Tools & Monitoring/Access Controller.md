access-controller

To be able to operate the system, you need to be defined as a user in the system, and these permissions are configured in the Access Controller. Your access to various applications is defined by the access group that you are assigned to. Execute permission means that members of an access group can view and read the information in that application.  While the Write permission means that the members can perform changes or create actions in that application. 

note

**Note!**

*   By default, members of the predefined group Administrator have full permissions for the Access Controller. You can enable these permissions for other groups as well.
    
*   When no members belong in the Administrator group, all users with full permissions for the Access Controller will have Administration access.
    
*   It is not possible to disable or delete the last active user with full permissions for the Access Controller. This is to prevent system lockout.
    
*   Members that are not part of the Administrator group will not be able to remove or modify the Administrator group and any of its group members.
    
*   Only one user may use the Access Controller with write permissions at any given time.
    
*   It is not possible to delete the last group with members that have full permissions for the Access Controller. This is to prevent system lockout.
    
*   It is possible to use SCIM via the REST HTTP interface to POST, GET, DELETE, PUT, and PATCH user and group configurations.
    

**Note!**

*   By default, members of the predefined group Administrator have full permissions for the Access Controller. You can enable these permissions for other groups as well.
    
*   When no members belong in the Administrator group, all users with full permissions for the Access Controller will have Administration access.
    
*   It is not possible to disable or delete the last active user with full permissions for the Access Controller. This is to prevent system lockout.
    
*   Members that are not part of the Administrator group will not be able to remove or modify the Administrator group and any of its group members.
    
*   Only one user may use the Access Controller with write permissions at any given time.
    
*   It is not possible to delete the last group with members that have full permissions for the Access Controller. This is to prevent system lockout.
    
*   It is possible to use SCIM via the REST HTTP interface to POST, GET, DELETE, PUT, and PATCH user and group configurations.
    

To open the desktop online Access Controller, Go to **Manage → Tools & Monitoring** and then select **Access Controller**.

System Logging Activity
-----------------------

Below are a list of activities that will trigger a system log entry related to Access Controller.

*   Create new user.
    
*   Update user details.
    
*   Change user password.
    
*   Create new SSO user upon first initial login.
    
*   SSO user’s group changes from group sync.
    

* * *

This section has the following subsections: