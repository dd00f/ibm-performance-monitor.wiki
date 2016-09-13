To instrument code, developers must either reuse one of the existing instrumentation layers or implement their own instrumentation.
 
# Using available measurement points

* JDBC activity can be measured using the [JDBC Wrapper](https://github.com/dd00f/ibm-performance-monitor/wiki/Instrumenting-a-JDBC-Driver)
* Servlet requests can be measured using a [Servlet Filter](https://github.com/dd00f/ibm-performance-monitor/wiki/Servlet-Request-Measurement)
* Inject measurements using [AspectJ](https://github.com/dd00f/ibm-performance-monitor/wiki/AspectJ-Instrumentation)

# Manual Instrumentation

Here is the recommended way to manually instrument code:

1. Create a Java Util Logger that will gather the logs you need. It is recommended to create one logger for each of the layer you want to measure in your application so that you may turn on/off each layer independently. In some products, we use the convention of regrouping all the loggers under the "com.ibm.service" logger so that turning on a single package enables us to gather all the logs. We then have refinements in the package hierarchy such as "com.ibm.service.entry" which logs important entry points in the application. The "com.ibm.service.detailed" package will contain loggers to log internal details such as JDBC interactions.
1. Create a com.ibm.commerce.cache.LogMetricGatherer linked to the java logger. This class will enable your code to know if metrics should be gathered (whether they are gathered in memory or in detailed log files)
1. Instrument the code. This should be done in a generic entry-exit point in your code that will cover multiple operations. Otherwise, customization of every operation is required.
1. When an operation starts, create a new com.ibm.commerce.cache.OperationMetric
1. Invoke the OperationMetric.startOperation method with the following parameters:
 * The name of the operation.
 * A flag indicating if caching is enabled.
 * The key-value pairs that will identify unique cache entries. Note that all parameters must be converted to strings at this point.
1. Invoke the LogMetricGatherer.gatherMetricEntryLog so that entry traces will be printed when they are enabled.
1. Perform your operation in a try / finally block so that metrics can be gathered even if the operation fails. Use a boolean flag to track if the operation was a success.
1. Invoke the OperationMetric.stopOperation method with the following parameters:
 * The size of the result in bytes. If you do not measure size, fill the result size with a minimum of 1 byte. If this step adds CPU overhead to your application, it is suggested to measure it only if the logger accepts a lower level of logs. This way, the CPU overhead can be configured dynamically by adjusting the log handlers. 
 * A flag indicating if the result was fetched from cache or not.
 * A boolean flag indicating if the operation was a success or not.
 * Note : At this point, the operation metric will automatically analyse the operation hierarchy and the time it took to perform the operation.
1. Log the operation metric by calling LogGatherer.gatherMetric. This will capture in memory statistics (if they are enabled) and print an exit entry in the log files (if the logger is enabled).

# Code Sample

```

import java.util.logging.Level;
import java.util.logging.Logger;
 
import com.ibm.commerce.cache.FileMetricGatherer;
import com.ibm.commerce.cache.LogMetricGatherer;
import com.ibm.commerce.cache.OperationMetric;
 
public class Sample {
 
    private static final Level MEASURE_CACHE_POTENTIAL_LEVEL = Level.FINE;
    private static final Level MEASURE_RESULT_SIZE_LEVEL = Level.FINER;
 
    public static Logger LOGGER = Logger.getLogger(Sample.class.getName());
    public static LogMetricGatherer LOG_GATHERER = new LogMetricGatherer(LOGGER);
 
    static {
        // set the level at which performance logs are gathered
        LOG_GATHERER.setLevel(MEASURE_CACHE_POTENTIAL_LEVEL);
    }
 
    /**
     * Perform an operation and capture the metrics required for cache potential
     * analysis.
     * 
     * This implementation uses a standard Java Logger.
     */
    public String performOperationUsingLogger(String value1, String value2) {
        OperationMetric metric = null;
        
        // only gather metrics if monitoring is enabled
        boolean logOperationMetric = LOG_GATHERER.isLoggable();
        if (logOperationMetric) {

            metric = new OperationMetric();
            String operationName = "performOperation";
            boolean isOperationCacheEnabled = false;
            
            // all the parameters name-value pairs, converted to a string format.
            String[] keyValuePairs = new String[] { "value1", value1,
                    "value2", value2 };

            metric.startOperation(operationName, isOperationCacheEnabled,
                    keyValuePairs);

            LOG_GATHERER.gatherMetricEntryLog(metric);
        }
 
        boolean success = false;
        String returnValue = "";
        try {
                // run the operation
                success = true;
        }
        finally {
            if (logOperationMetric) {
                // use the logger level to determine if we should perform 
                // an expensive size measurement.
                boolean logSize = LOG_GATHERER.getLogger().isLoggable(
                        MEASURE_RESULT_SIZE_LEVEL);
                int resultSize = 1;
                if (logSize) {
                    // perform a more expensive result size measurement
                    resultSize = returnValue.toString().size();
                }
                boolean isResultFetchedFromCache = false;
                metric.stopOperation(resultSize, isResultFetchedFromCache, success);
     
                LOG_GATHERER.gatherMetric(metric);
            }
        }
        return returnValue;
    }
}

```

# Starting new threads / using thread pools

If your application needs to delegate work on separate threads, it is recommended to propagate the parent operation identifier on the new threads so that stack reports will produce a complete analysis of an operation.
Here is a code sample that shows how to propagate the thread context.
 
```
public class Sample {
    /**
     * Sample code to show how to propagate the parent operation identifier when
     * starting a new thread.
     * 
     * @throws InterruptedException
     *             unexpected
     */
    public void startThreadSample() throws InterruptedException {
 
        // propagate the call hierarchy across threads
        final Long parentID = OperationMetric
                .getThreadParentOperationIdentifier();
 
        Thread myThread = new Thread(new Runnable() {
            @Override
            public void run() {
                OperationMetric.setThreadParentOperationIdentifier(parentID);
                // perform work
            }
        });
 
        myThread.start();
        myThread.join();
    }
}
```