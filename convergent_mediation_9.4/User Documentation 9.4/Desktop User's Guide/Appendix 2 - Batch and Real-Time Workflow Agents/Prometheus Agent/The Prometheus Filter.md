Use this filter to configure the Prometheus metrics to be exposed for scraping.

The purpose of the Prometheus Filter is to prevent metric flooding in the Prometheus host storage.

The filter is inclusive (whitelist-style) — you define which metrics to include. Only matching metrics will be exposed for scraping. Except in the situation where no Prometheus Filter exists or all existing Prometheus Filters are disabled, then all available metrics are exposed for scraping. The exception is MIM metrics from batch workflows. In the case of MIMs from batch workflows, no metrics will be collected unless there is a filter whitelisting them.

A Prometheus filter consists of one or more metric filters. Each metric filter has a **Metric Name Filter** and one or more **Label Filters**. A metric that passes at least one of the metric filters will be exposed for scraping.

_Example of a Prometheus filter with one metric filter with no label filters._

**Setting**

**Description**

Enabled

Whether this Prometheus Filter is enabled or not. 

Metric Name Filter

A filter is applied to the metric name.

Label Filter(s)

A filter that applies to a label that exists on the metric(s) passes the corresponding metric name filter. 

### Steps to add a Metric Name Filter

To add a metric filter, take the following steps:

1.  Click the **Add** button.   
     
    
2.  In the displayed dialog, enter a **Metric Name Filter** in the form of a regular expression.   
     
    
3.  Optionally, specify one or more label filters by entering the **Label** along with a corresponding **Label Value Filter.**  
    The **Label Value Filter** has to be entered in the form of a regular expression.   
    
4.  Click **Add** to add the metric filter.  
    
5.  Click **Close** when done. 
    

_Add Metric Name Filter dialog_

For example, five metric filters are configured. See the detailed description in the table below.

**Setting**

**Label Value Filter**

**Description**  

jvm\_.\*  
java\_.\*  
process\_.\*  

  

Will give you Global statistics (JVM, processes, event management).

com\_digitalroute\_event.\*

  

MIM metrics related to the event handling system.  

com\_digitalroute\_wf\_.\*

workflow=Default.myWorkflow.\*

Workflow MIM metrics for the workflows in the Default folder that have names beginning with "myWorkflow".