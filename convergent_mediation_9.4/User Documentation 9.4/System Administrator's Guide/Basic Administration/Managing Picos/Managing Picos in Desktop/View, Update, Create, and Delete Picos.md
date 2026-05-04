This page describes how you can view, update, create, and delete picos in the **Pico Management** screen in Desktop.

View Picos
==========

To view the existing picos, open the **Pico Management** screen by clicking on the **Manage** screen option in Desktop and then clicking on **Pico Management**. 

_Pico Management_

All picos in the different containers are displayed with the following information:

Column

Description

Name

At the top level in this column, all the containers in the system are displayed. Click on the arrow to the left of the container name to expand/collapse the list of picos within each container. Each pico is displayed with its defined name, e g platform, ec1, ec2, sc1.

Type

This column displays the pico type; container, platform, ec, or sc.

State

This column displays the current state of the pico; Not-started, Starting, Restarting, Stopping, or Running

Action

This column contains an **Edit** button that you can use to edit the pico configuration. Only picos of ec and sc types can be edited.

Update Picos
============

To edit a pico configuration:

1.  In the **Pico Management** screen, click on the **Edit** button for the pico you want to update.  
      
    The **Edit Pico** dialog will open up.  
      
      
    _Edit Pico dialog  
      
    _
2.  Update the pico configuration as described in .  
      
    
3.  You can click on the **View Resolved Config** button to exit edit mode and view the full pico configuration. Click on the button again to resume editing.  
      
    
4.  When you are finished, click on the **Save** button.  
      
    The **Update Pico Configuration** dialog will open up, asking you if you are sure you want to update.  
      
      
    _Update Pico Configuration dialog_  
      
    
5.  Click **OK** if you are sure.  
      
    When the updates have been applied, you will get a message that the update was successful.  
      
    

Create a New Pico
=================

To create a new pico configuration:

1.  In the **Pico Management** screen, click on the **New Pico** button.  
      
    The **Create New Pico** dialog will open up.  
      
      
    _Create New Pico dialog  
      
    _
2.  Select for which container you want to create the pico in the **Container** drop-down list.  
      
    
3.  Enter a name for the pico in the **Name** field. If the name already exists you will be notified with a red warning text and will have to enter another name to proceed.  
      
    
4.  Select which template you want to use in the **Template** drop-down list. The editable parameters in the selected template will be displayed in the coding area beneath. See  for more information about the templates.  
      
    
5.  Edit the parameters as described in .  
      
    
6.  If you want to view the template you can click on the **View Template** button. Click on the button again to revert to edit mode.  
      
    
7.  Click on the **Create Pico button** when you are finished.  
      
    When the pico has been created, you will get a message that the pico was successfully created.  
      
    

Deleting Picos
==============

Picos can only be deleted when they are not running.

To delete a pico:

1.  In the **Pico Management** screen, stop the pico as described in .  
      
    
2.  Click on the **Delete** button for the pico.  
      
    The **Delete Pico** dialog will open up asking you if you are sure you want to delete the pico.  
      
      
    _Delete Pico dialog_  
      
    
3.  Click **OK** if you are sure.  
      
    When the pico has been deleted, you will get a message saying that the pico was successfully deleted.