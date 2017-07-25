
The cache measurement tool is bundled with a MongoDB driver wrapper that is used to intercept all MongoDBcalls, measure the execution time and estimate the size of the result set.
 
# How to install

Import the Mongo driver wrapper in your pom.xml.

    <dependency>
      <groupId>com.ibm.profiler</groupId>
      <artifactId>com.ibm.profiler.mongo</artifactId>
      <version>${profiler.version}</version>
      <exclusions>
      	<exclusion>
      		<groupId>org.apache.commons</groupId>
      		<artifactId>commons-lang3</artifactId>
      	</exclusion>
      </exclusions>
    </dependency> 

When your application establishes a session to MongoDB, you must wrap the connection with a profiled session:

    import com.ibm.profiler.mongo.ProfiledMongoClient;

    public ProfiledMongoClient getMongoClient() {
        	MongoClient client = ... // Create your normal MongoClient here.
        	ProfiledMongoClient profiledClient = new ProfiledMongoClient(client);
    }



# How to use for logging

The profiled Mongo session will use a java.util.Logger named "com.ibm.detailed.MongoLogger". You can turn it on to the FINE level or below to get performance metrics printed in your logs.

# How to use for in memory metrics

Follow instructions in this wiki to enable the [in memory metrics](https://github.com/dd00f/ibm-performance-monitor/wiki/In-Memory-Metric-Gathering)


