This section describes the Prometheus forwarding agent. The Prometheus agent is available for both real-time and batch workflow configurations. This agent lets you publish metrics in a format that can be scraped by a Prometheus instance. The metrics can then be visualized using Grafana. Follow the official Grafana documentation here: [https://grafana.com/docs/grafana/latest/](https://grafana.com/docs/grafana/latest/). To configure Prometheus, see [https://prometheus.io/docs/introduction/overview/](https://prometheus.io/docs/introduction/overview/).

Use the Prometheus filter to configure the metrics that are going to be exposed for scraping, see The Prometheus Filter.

_The Prometheus forwarding agent stores metrics in a cache. The cached metrics are published in an endpoint that is scraped by Prometheus._ 

You can configure a maximum number of metrics stored until Prometheus scrapes them. When you scrape a metric it is automatically deleted. You can also set an expiration time for a metric.

Endpoint
--------

Each Execution Context exposes an endpoint that can be scraped by a Prometheus instance at:

<ec\_host>:<ec\_webport>/metrics/

It is possible to configure how many metrics to store and for how long a cache can hold. This is configured via Execution Context Properties:

Property

Description

`mz.metrics.cache.size.max`

Maximum number of records in the metrics cache. The default value is 10000.

`mz.metrics.cache.expire`

Maximum time in seconds before a metric is removed from the cache. The default value is 300.

note

**Note!**

This property is only valid for data that is not read (and the number of records in the `mz.metrics.cache.size.max` property is not reached). Data that are read are removed immediately.

**Note!**

This property is only valid for data that is not read (and the number of records in the `mz.metrics.cache.size.max` property is not reached). Data that are read are removed immediately.

The cache is shared by all workflows running in the Execution Context so its size has to be set accordingly, that is, to the expected metric flow throughput. Each Prometheus scrape empties the cache so the cache size should be set to minimum   
<number\_of\_metrics\_expected\_per\_second> \* <prometheus\_scrape\_interval>.

note

**Note!**

Metrics stored in the cache are read-only-once. Manual querying of the endpoint will result in data missing in Prometheus.

**Note!**

Metrics stored in the cache are read-only-once. Manual querying of the endpoint will result in data missing in Prometheus.

Compatibility with System Insight
---------------------------------

It is possible to replace the System Insight agent with the Prometheus agent without making any changes to the existing workflows. This is done by simply replacing the System Insight Forwarding agent with the Prometheus Forwarding Agent.

A few restrictions apply:

*   All metrics created with the use of a `Measurement` UDR are exposed as a `GAUGE` type.
    
*   Each value stored inside the `fields` field of the `Measurement` UDR is reported as a separate metric. 
    
*   The `CATEGORY`  field is not used. If it is still needed it has to be assigned to `NAME` fields of the `Prometheus` UDR. See Prometheus UDR Type for more information.
    
*   If the `System Insight` UDR field `fields` contains many measurements, each is reported as a separate metric.
    
*   Use the Prometheus Node Exporter to obtain the host hardware metrics. See [https://prometheus.io/docs/guides/node-exporter/](https://prometheus.io/docs/guides/node-exporter/) for more information.
    

falsetruefalsetruetruetruetruefalse

* * *

The section contains the following subsections: