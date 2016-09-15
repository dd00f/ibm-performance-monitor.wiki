![Kibana Sample](https://raw.githubusercontent.com/dd00f/ibm-performance-monitor/master/com.ibm.profiler/src/site/Kibana-profiler.png)

Kibana integration allows you to gather a high number of metrics with low overhead to performance. The overhead is low enough to run on production systems.

## Grafana or Kibana ?

Both systems have their pros and cons, here are the pros of both systems :

### Grafana

* High Frequency Tracking : Can track metrics in small increments efficiently. For instance, tracking metrics in 1 to 10 second increments takes very little disk space compared to Kibana.
* Powerful functions : Using Graphite functions, it's possible to create efficient ways to visualize your metrics.

### Kibana

* Powerful queries : It's easy to query metrics by name and filter in/out the data you need.
* Metric Count : It doesn't take much space to store metrics on thousands of different operations, something that would take a lot of disk space on Grafana.

Overall, using a mix of both tools is beneficial. We recommend using Grafana as the central one-stop view of the health of your systems. If something goes wrong, Kibana is then used get more details about the problem (using detailed metrics and log aggregation).

## How to enable the Kibana integration

1. Install Elastic Search, Logstash and Kibana on a server.
2. Load the profiler elastic search index template.
3. [Instrument your code](https://github.com/dd00f/ibm-performance-monitor/wiki/How-to-instrument-code).
4. Enable [in-memory metric gathering and a periodic CSV file printer](https://github.com/dd00f/ibm-performance-monitor/wiki/In-Memory-Metric-Gathering).
5. Configure logstash to parse the CSV lines
6. Install and configure FileBeat to read the CSV files.
7. Run your application

## Install Elastic Search, Logstash and Kibana

You can manually install each of those components, or leverage existing docker images that install those components for you.


