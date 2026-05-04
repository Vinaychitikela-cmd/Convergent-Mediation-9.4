The Groups tab in the Access Controller Desktop Online dashboard will allow you to create new access groups, update existing access groups and remove an access group.

These actions will require a user to have Write permission for Access Controller.

Users with the Execute permission can only view the access groups.

Groups Table
============

A list of access groups will be displayed in the Groups Table when clicking into the Groups tab.

Administrator is a predefined access group. By default, this group has full access to all the activities and functions in the system and it cannot be deleted. You are only permitted to change the Access Controller permissions for the Administrator group.

_Groups table with 3 defined groups._

Add Group
---------

To add a new group to the system:

1.  Click **New Group** button**.**
    
2.  Fill in the details according to the description below and click **Save** button.
    

**Setting**

**Description**

Name

Enter the name of the group. Valid characters are: A-Z, a-z, 0-9, '-', '.' and '\_'

Description

Descriptive information about the group.

Allow Access Through SCIM

Check to enable access through SCIM API.  Refer [SCIM](https://infozone.atlassian.net/wiki/pages/createpage.action?spaceKey=MD93&title=SCIM&linkCreation=true&fromPageId=204998278)

Application

This column is a list of all the applications in the system.

Execute

Check to enable the members of the access group to start an instance of the relevant application or view the data. Clear to prohibit the access group members from using it.

Write

Check to enable the members of the access group to edit and save a configuration within the relevant application.

note

**Note!**

When access group A is granted Write access to an application, if any of the configuration related to the application has their permission set to access group B, members of access group A that are not members of access group B will not have any permission to work on the configuration. For more information on how to set access groups in your configuration, refer to the  Permission Tab under Configuration View.

**Note!**

When access group A is granted Write access to an application, if any of the configuration related to the application has their permission set to access group B, members of access group A that are not members of access group B will not have any permission to work on the configuration. For more information on how to set access groups in your configuration, refer to the  Permission Tab under [Configuration View](/wiki/spaces/MD94/pages/352137286/Configuration+View).

Checking Write for Data Management and Tools & Monitoring features will allow members of the access group to manipulate the data contained within.

Clear to prohibit the user from doing so.

Application Category

A drop down menu that allows the user to filter on application type. Options are ALL, CONFIGURATION, INSPECTOR, TOOL, WEB, WEB\_API.

Select All

Enables **Write** (if applicable) and **Execute** for all permissions in the chosen category.

Deselect All

Disables **Write** and **Execute** for all permissions in the chosen category.

For information about how to modify configuration permissions, see Build View.

note

**Note!**

For LDAP users to be able to login, you will have to create an Access Group with the same name as the LDAP Group name that is tied to the LDAP user.

**Note!**

For LDAP users to be able to login, you will have to create an Access Group with the same name as the LDAP Group name that is tied to the LDAP user.

_Access Controller - Add New Access Group screen_

Edit Group
----------

To add edit a group in the system:

1.  Click **Edit** button on the selected Group**.**
    
2.  Make changes and click **Save** button.
    

note

**Note!**

Group Name cannot be changed.

**Note!**

Group Name cannot be changed.

_Access Controller - Edit Access Group screen_

Delete Group
------------

To add edit a group in the system:

1.  Click **Delete** button on the selected Group**.**
    
2.  Click **Delete** button on the confirmation message.
    

note

**Note!**

The Administrator Group is not allowed to be deleted.

**Note!**

The Administrator Group is not allowed to be deleted.

_Access Controller - Delete Access Group confirmation message_