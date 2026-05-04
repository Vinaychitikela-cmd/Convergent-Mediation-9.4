To create a KPI profile and service model using the Model Builder, click on the **New Configuration** button in the **Configuration** view and select **KPI Profile**.

_KPI Management profile configuration_

Follow these instructions to define your service model:

Dimension
=========

To create a dimension:

1.  Click on the arrow sign before **Dimension** to expand this section.
    
    _Dimension definitions_
    
2.  Click on **Add** to open the **Add Dimension** screen.
    
    _Add Dimension dialog_
    
3.  Click on the **Add** button to open the **Add UDR Data** screen.
    
    _Add UDR Data dialog_
    
4.  Enter the name of the UDR type to be processed in the **UDR Type Name** field and the name of the mapping field within the UDR in the **UDR Mapping Fields**, and click **OK**.
    
5.  Repeat the previous two steps for all the UDR types and mapping fields you want to have in your Dimension.
    
6.  When you are finished, click **OK** to close the **Add Dimension** screen and save your dimensions.
    
7.  Create all the dimensions you want to have in the same way.
    

Trees
=====

To create a tree:

1.  Click on the arrow sign before Tree to expand this section.
    
    _Service model tree_
    
2.  Click on the **Add Root** button to create the root element(s) you want to have.
    
3.  Click on the **Add Leaf** button to create the tree structure(s) you want to have.
    
4.  Repeat for all the trees you want to define
    

Metrics
=======

To create metrics:

1.  Click on the arrow sign before Metric to expand this section.
    
    _Metric definitions_
    
2.  Click on the **Add** button to open the **Add Metric** screen.
    
    _Add Metric dialog_
    
3.  Enter a name for the metric in the **Metric Name** field, and select a function in the **Function** drop-down list.
    
4.  Click on the Add button to open the Add Expression screen.
    
    _Add Expression dialog_
    
5.  Select the UDR type in the **Dimension type name** enter your expression in the **Expression** field, and click **OK**. See [2.3.3 metric](https://infozone.atlassian.net/wiki/display/MD9/2.3.3+metric) for information on how to write an expression.
    
6.  Repeat the previous two steps for all the expressions you want to add, and then click **OK** to save and close the **Add Metric** screen.
    
7.  Repeat this procedure for all the metrics you want to add.
    

Thresholds - Options
====================

To create thresholds:

1.  If you want to create thresholds, click on the arrow sign before Threshold to expand this section, otherwise, skip to the KPI section.
    
    _Threshold definitions_
    
2.  Click on the Add button to open the **Add Threshold** screen.
    
    _Add Threshold dialog_
    
3.  Enter a name for the threshold in the **Name** field, and select the **Order Descending** checkbox if you want the thresholds to be evaluated in descending order.
    
4.  Click on the Add button to open the **Add Threshold Level Data** screen.
    
    _Add Threshold Level Data_
    
5.  Enter a name for the level in the **Level Name** field, a description in the **Alarm Description** field, and the value in the **Value** field, and click **OK**.
    
6.  Repeat the previous two steps to add all the levels for your threshold, click **OK** to save your Threshold, and close the **Add Threshold** screen.
    
7.  Repeat steps 2-5 for all thresholds you want to add.
    

KPIs
====

To create kpis:

1.  Click on the arrow sign before KPI to expand this section.
    
    _KPI definitions_
    
2.  Click on the Add button to open the Add KPI dialog.
    
    _Add KPI_
    
3.  Enter a name for the KPI in the **Name** field, select the node path, i.e. the path through your defined trees, in the **Node Path** drop-down-list, and select the **Immediate Alarm** checkbox if you want an alarm to be generated at the first occurrence.
    
4.  Select the **Use KPI expression** checkbox if you want to enter a KPI expression that is not already defined by a metric. The field below will then change name to KPI Expression and you can enter your expression. See [2.3.3 metric](https://infozone.atlassian.net/wiki/display/MD9/2.3.3+metric) for information on how to write an expression.
    
5.  Leave the **Use KPI expression** checkbox unselected if you want to use a defined metric and select the metric you want to use in the **Metric** field.
    
6.  Select an optional threshold in the **Threshold** drop-down list, enter a time interval in seconds in the **Window Size** field, and click **OK** to save your KPI.
    
7.  Repeat the procedure for all the KPIs that you want to add. If you have selected the **Aggregated Output** option in the profile, the window size has to be the same for all KPIs, and you will enter this at the top of the profile next to the **Aggregated Output** check box.
    

Finish
======

To finish off:

1.  Click on the **Validate** button in the profile to check that your configuration is valid.
    
2.  Click on the **Save** button, select a folder, and enter a name to save your profile.
    

The KPI profile is now ready for deployment

**Hint!**

If you want to enter the service model in JSON format, click on the **Model** view and either enter your JSON format directly or paste it in if you have it saved elsewhere. The format should be entered as described in Object Types. For a complete example, see Service Model Definition.