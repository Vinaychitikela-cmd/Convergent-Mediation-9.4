This page describes the steps to set up a Prometheus monitoring server to obtain metrics data from your deployment.

Prerequisites
=============

The following must be completed before setting up Prometheus:

*   Download the latest LTS release of Prometheus for your operating system from [Download | Prometheus](https://prometheus.io/download/).
    
*   Extract the binaries. For more information, refer to [Getting started | Prometheus](https://prometheus.io/docs/prometheus/latest/getting_started/#downloading-and-running-prometheus).
    

Setup with example Prometheus configuration file
------------------------------------------------

1.  Go to the extracted Prometheus directory.
    
2.  Create a yaml file named `prometheus_mz.yaml` as follows.
    
    \` to any timeseries scraped from this config. #- job\_name: 'prometheus' # # metrics\_path defaults to '/metrics' # # scheme defaults to 'http'. # static\_configs: # - targets: \['localhost:9090'\] - job\_name: 'mz' static\_configs: - targets: \['localhost:8888'\] # port defined in the topo STR config labels: pico: 'platform' - targets: \['localhost:9090'\] # port defined in the topo STR config labels: pico: 'ec1'\]\]>

Configuring JMX exporter for Platform server
--------------------------------------------

To enable Prometheus to scrape metrics from your Platform, you need to configure the JMX exporter. The JMX exporter will expose and export all the metrics from your Platform, allowing Prometheus server to collect them.

Follow the steps below to configure the JMX exporter.

1.  Create a yaml file named `jmxExporter.yml` as follows.  
    For more information on the yaml file, refer to [jmx\_exporter/docs at main · prometheus/jmx\_exporter (github.com)](https://github.com/prometheus/jmx_exporter/tree/main/docs).
    
2.  Add the following `jvmargs` to the `platform topo` configuration.
    
    /jmxExporter.yaml"\]'\]\]>
3.  Restart the Platform.
    

Starting a Prometheus
---------------------

To start the Prometheus, use the following command:

**Info!**

By default, Prometheus listens on port 9090, which may conflict with the default port of EC1. You can change the listening port using the `--web.listen-address` argument as shown above.