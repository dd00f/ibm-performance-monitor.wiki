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

Overall, using a mix of both tools is beneficial. We recommend using Grafana as the central one-stop view of the health of your systems. Kibana is then used if anything seems wrong to dig in for more details (using detailed metrics and log aggregation).

## How to enable the integration

1. [Instrument your code](https://github.com/dd00f/ibm-performance-monitor/wiki/How-to-instrument-code).
2. Enable [in-memory metric gathering and a periodic CSV file printer](https://github.com/dd00f/ibm-performance-monitor/wiki/In-Memory-Metric-Gathering).
3. Configure a log parsing tool like FileBeat to read the CSV files.
4. Configure ...




