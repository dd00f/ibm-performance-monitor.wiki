The cache measurement tool is bundled with a JDBC driver wrapper that is used to intercept all JDBC calls, measure the execution time and estimate the size of the result set.
 
How to install

# Option 1 : Manual JDBC Injection

If your application fetches it's own JDBC driver:

1. Bundle JDBCProfiler.jar within your application.
1. Use one of the wrapped data source or driver for your database:
 * com.ibm.issw.jdbc.wrappers.WrappedDB2DataSource;
 * com.ibm.issw.jdbc.wrappers.WrappedDB2JCCDataSource;
 * com.ibm.issw.jdbc.wrappers.WrappedDerbyDataSource;
 * com.ibm.issw.jdbc.wrappers.WrappedOracleDataSource;
 * com.ibm.issw.jdbc.wrappers.WrappedOracleDriver;
1. Run your application as usual.
 
# Option 2 : Use a JDBC driver provided by an application server

If your application fetches it's own JDBC driver:

1. Bundle JDBCProfiler.jar in a folder that can be used by your application server.
 * For example, in WAS 7, you need to put the JAR in %WAS_DIR\lib\ext
1. Configure your JDBC datasource to use the appropriate class:
 * com.ibm.issw.jdbc.wrappers.WrappedDB2DataSource;
 * com.ibm.issw.jdbc.wrappers.WrappedDB2JCCDataSource;
 * com.ibm.issw.jdbc.wrappers.WrappedDerbyDataSource;
 * com.ibm.issw.jdbc.wrappers.WrappedOracleDataSource;
 * com.ibm.issw.jdbc.wrappers.WrappedOracleDriver;
1. Run your application as usual.

# How To Configure

The JDBC wrapper will use the following logger to enable/disable the capture of JDBC statements :
``com.ibm.service.detailed.JdbcLogger``

With a log level of FINE or lower, performance metrics will be captured.

With a log level of FINER or lower, performance metrics will be captured with the estimated size of the result set.
