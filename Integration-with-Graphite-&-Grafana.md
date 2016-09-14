![Sample Grafana Dashboard](https://raw.githubusercontent.com/dd00f/ibm-performance-monitor/master/com.ibm.profiler/src/site/Grafana-Operation.png)

Grafana can be used to monitor important metrics gathered by the profiler at a high frequency. This integration works by installing a Java Agent on your JVM that will query the JMX API used to expose the metrics and publish them to Graphite.
Grafana can then query Graphite to show the metrics in dashboards.

To enable this integration, you must follow these steps :

1. [Instrument your code](https://github.com/dd00f/ibm-performance-monitor/wiki/How-to-instrument-code).
2. Enable [in-memory metric gathering](https://github.com/dd00f/ibm-performance-monitor/wiki/In-Memory-Metric-Gathering).
3. Add a monitoring agent to your JVM.

##  Enable [in-memory metric gathering](https://github.com/dd00f/ibm-performance-monitor/wiki/In-Memory-Metric-Gathering).

The minimum configuration to enable Graphite/Grafana integration is to enable in memory metric gathering using the following JVM property during startup :

    -Dcom.ibm.logger.performanceLogger.enabled=true 


## Adding a monitoring agent to your JVM

We use the [jmxtrans-agent](https://github.com/jmxtrans/jmxtrans-agent) in order to poll the metrics and send them to Graphite/Grafana. You can read about the agent documentation on their project page.

For example, in your JVM startup arguments, you can add the agent this way : 

    -javaagent:/lib/jmxtrans-agent-1.0.10-SNAPSHOT.jar=/lib/jmxtrans-agent.xml

## Configuring JMXTrans agent

The jmxtrans-agent.xml file will specify which metric to extract. 

A few important things to note about this file : 

### Running totals vs Intervals

You can differentiate between running totals and time based interval metrics using the following syntax:

Running totals : 

    <query objectName="com.ibm.profiler:ID=JDBC_All_Operations,interval=*,MetricType=TotalLogEntry" 
    attribute="CallCount"/>

Intervals : 

    <query objectName="com.ibm.profiler:ID=JDBC_All_Operations,interval=*,MetricType=TimeIntervalLogEntry" 
    attribute="CallCount"/>

### Wildcard patterns

Wildcards can be used to fetch all the metrics which match a specific pattern. For example : 

    <query objectName="com.ibm.profiler:ID=&quot;Servlet : Request*&quot;,interval=*,MetricType=TotalLogEntry" 
    attribute="CallCount"/>

This example will capture all the request that contain the prefix "Servlet : Request"

### Use Quotes in operation names containing spaces

If the operation name doesn't contain spaces, no quotes are required. If the operation name does contain spaces, then XML escaped "&quot;" characters must be included in the naming pattern.

Example without spaces in the name : 

    <query objectName="com.ibm.profiler:ID=JDBC_All_Operations,interval=*,MetricType=TimeIntervalLogEntry" 
    attribute="CallCount"/>

Example with spaces in the name : 

    <query objectName="com.ibm.profiler:ID=&quot;Servlet : Request*&quot;,interval=*,MetricType=TotalLogEntry" 
    attribute="CallCount"/>

### Name prefix convention

Metrics sent to Graphite/Grafana will contain a dotted notation prefix. We recommend to use this prefix to identify which server and application created the metrics by adjusting the "namePrefix" configuration value in the graphite output. This will enable the creation of templated Grafana dashboards that can monitor multiple servers and multiple applications.

For example, modify the following configuration
    <namePrefix>server.SERVERNAME.app.APPNAME.</namePrefix>

To embed a short name for your server and your application like so : 
    <namePrefix>server.mytestmachine.app.myapplication.</namePrefix>



### Full sample

[Full Sample configuration file.](https://raw.githubusercontent.com/dd00f/ibm-performance-monitor/master/com.ibm.profiler/src/site/jmxtransagent/jmxtransagent.xml)

### Sample Grafana Dashboards

You can import the following sample Grafana dashboards to get started : 

The [JVM dashboard](https://raw.githubusercontent.com/dd00f/ibm-performance-monitor/master/com.ibm.profiler/src/site/grafana/JVM.json) Allows you to browse basic JVM properties.

The [JVM Operation dashboard](https://raw.githubusercontent.com/dd00f/ibm-performance-monitor/master/com.ibm.profiler/src/site/grafana/JVM%20Operation.json) Allows you to browse data about specific operations.




