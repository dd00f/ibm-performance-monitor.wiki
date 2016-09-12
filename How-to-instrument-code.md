Tools and techniques to instrument code in order to measure cache potential. 
The cache measurement tool supports any application that runs Java.
To instrument code, developers must either reuse one of the existing instrumentation layers or implement their own instrumentation.
 
# Using available measurement points

* JDBC activity can be measured using the JDBC Wrapper
* Servlet requests can be measured using a Servlet Filter
* Manual Instrumentation

Here is the recommended way to manually instrument code:

1. Use a logging mechanism like Java Logging.
1. Configure a log handler to capture all the performance logs we will generate.
1. Ensure the log handler will accept the generated log level.
1. Ensure the log handler has enough disk space allocated to capture all the performance logs you need. It takes approximately 1kb of space for each log entry.
1. Optionally, create a dedicated Logger for performance metrics with it's own dedicated handler so that your application won't miss typical application logs with cache measurement logs.
1. Instrument the code to measure. This should ideally be done in a generic entry-exit point in your code that will cover multiple operations. Otherwise, customization of every operation is required.
1. When an operation starts, create a new com.ibm.commerce.cache.OperationMetric
1. Invoke the startOperation method with the following parameters:
The name of the operation.
A flag indicating if caching is enabled.
The key-value pairs that will identify unique cache entries.
Note that all parameters must be converted to strings at this point.
1. Perform your operation
1. Invoke the stopOperation method with the following parameters:
The size of the result in bytes.
Note 1 : If this step adds CPU overhead to your application, it is suggested to measure it only if the logger accepts a lower level of logs. This way, the CPU overhead can be configured dynamically by adjusting the log handlers.
Note 2 : If you do not measure size, fill the result size with a minimum of 1 byte.
A flag indicating if the result was fetched from cache or not.
At this point, the operation metric will automatically analyse the parent operation hierarchy as well as the time it took to perform the operation.
1. Log the operation metric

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
    public void performOperationUsingLogger() {
        OperationMetric metric = null;
        
        // only log cache metrics if we log them to minimize overhead
        // if the metrics aren't actively used.
        boolean logOperationMetric = LOG_GATHERER.isLoggable();
        if (logOperationMetric) {
            metric = new OperationMetric();
            String operationName = "performOperation";
            boolean isOperationCacheEnabled = true;
            
            // all the parameters name-value pairs, converted to a string format.
            String[] keyValuePairs = new String[] { "parameter1", "value1",
                    "parameter2", "value2" };
            metric.startOperation(operationName, isOperationCacheEnabled,
                    keyValuePairs);
        }
 
        // run the operation
 
        if (logOperationMetric) {
            // use the logger level to determine if we should perform 
            // an expensive size measurement.
            boolean logSize = LOG_GATHERER.getLogger().isLoggable(
                    MEASURE_RESULT_SIZE_LEVEL);
            int resultSize = 1;
            if (logSize) {
                // perform a more expensive result size measurement
            }
            boolean isResultFetchedFromCache = false;
            metric.stopOperation(resultSize, isResultFetchedFromCache);
 
            LOG_GATHERER.gatherMetric(metric);
        }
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