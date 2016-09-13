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

## Instrumenting WebSphere Liberty

WebSphere Liberty requires the specification of a dataStoreHelperClass to work with certain database types. Modify the server.xml to specify the JDBC driver JARs, the profiler JARs like so :

### Sample for Oracle
```
<server>
 <library id="JDBC-Driver" name="JDBC-Driver">
  <fileset dir="${wlp.install.dir}/../../lib/" includes="ojdbc6.jar"/>
  <fileset dir="${wlp.install.dir}/../../lib/" includes="commons-lang3-3.1.jar" />
  <fileset dir="${wlp.install.dir}/../../lib/" 
    includes="com.ibm.profiler.jdbc-1.3.0.0.jar,com.ibm.profiler.core-1.3.0.0.jar" />
 </library>
 <dataSource id="test" jndiName="jdbc/test"
    dataStoreHelperClass="com.ibm.websphere.rsadapter.Oracle11gDataStoreHelper">
  <jdbcDriver libraryRef="JDBC-Driver" 
    javax.sql.ConnectionPoolDataSource="com.ibm.issw.jdbc.wrappers.WrappedOracleDataSource"
    javax.sql.DataSource="com.ibm.issw.jdbc.wrappers.WrappedOracleDataSource"/>
  <properties.oracle databaseName="MYDB" serverName="127.0.0.1" 
    user="myUser" password="myPassword" portNumber="1521"/>
 </dataSource>
</server>
```
### Sample for DB2
```
<server>
 <library id="JDBC-Driver" name="JDBC-Driver">
  <fileset dir="${wlp.install.dir}/../../lib/" includes="db2jcc.jar,db2jcc_license_cu.jar"/>
  <fileset dir="${wlp.install.dir}/../../lib/" includes="commons-lang3-3.1.jar" />
  <fileset dir="${wlp.install.dir}/../../lib/" 
    includes="com.ibm.profiler.jdbc-1.3.0.0.jar,com.ibm.profiler.core-1.3.0.0.jar" />
 </library>
 <dataSource id="ccprod" jndiName="jdbc/ccprod"  
    dataStoreHelperClass="com.ibm.websphere.rsadapter.DB2UniversalDataStoreHelper">
  <jdbcDriver libraryRef="JDBC-Driver" 
     javax.sql.ConnectionPoolDataSource="com.ibm.issw.jdbc.wrappers.WrappedDB2DataSource"
     javax.sql.DataSource="com.ibm.issw.jdbc.wrappers.WrappedDB2DataSource"/>
  <properties.db2.jcc currentSchema="replacedbschema" databaseName="replacedatatabase" serverName="replacedbhost" 
    user="replacedbuser" password="replacedbpassword" portNumber="1234567890" />
 </dataSource>
</server>
```


# How To Enable

The JDBC wrapper will use the following logger to enable/disable the capture of JDBC statements :
``com.ibm.service.detailed.JdbcLogger``

With a log level of FINE or lower, performance metrics will be captured.

With a log level of FINER or lower, performance metrics will be captured with the estimated size of the result set.
