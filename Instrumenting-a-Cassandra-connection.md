The cache measurement tool is bundled with a Cassandra driver wrapper that is used to intercept all Cassandra calls, measure the execution time and estimate the size of the result set.
 
# How to install

When your application establishes a session to Cassandra, you must wrap the connection with a profiled session:

    import com.ibm.profiler.cassandra.ProfiledSession;

    public Session getCassandraSession() {
        cluster = Cluster.builder().addContactPoint("127.0.0.1").build();
        Session session = cluster.connect();
        ProfiledSession profiledSession = new ProfiledSession(session);
        return profiledSession;
    }

# How to use for logging

The profiled cassandra session will use a java.util.Logger named "com.ibm.detailed.cassandra.CassandraLogger". You can turn it on to the FINE level or below to get performance metrics printed in your logs.

# How to use for in memory metrics

Follow instructions in this wiki to enable the [in memory metrics](https://github.com/dd00f/ibm-performance-monitor/wiki/In-Memory-Metric-Gathering)