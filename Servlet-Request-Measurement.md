The servlet request measurement filter is used to measure caching potential at the servlet level.
It is bundled in the CacheMeasurementServletFilter.jar

# How to install

1. Copy the CacheMeasurementServletFilter.jar and the CacheMeasurement.jar where it can be accessed by your WAR project.
1. Modify the web.xml file of your WAR project to inject the filter. (usually located under WebContent\WEB-INF\web.xml )
```
<filter>
    <description>CachePerformanceFilter to measure the potential efficiency of caching.</description>
    <display-name>CachePerformanceFilter</display-name>
    <icon/>
    <filter-name>CachePerformanceFilter</filter-name>
    <filter-class>com.ibm.commerce.dynacache.filter.CachePerformanceFilter</filter-class>
    <init-param>
        <param-name>ServletName</param-name>
        <param-value>CachePerformanceFilter</param-value>
    </init-param>
</filter>    
<filter-mapping>
    <filter-name>CachePerformanceFilter</filter-name>
    <url-pattern>/*</url-pattern>
    <dispatcher>REQUEST</dispatcher> 
    <dispatcher>FORWARD</dispatcher>
    <dispatcher>INCLUDE</dispatcher>
    <dispatcher>ERROR</dispatcher>
</filter-mapping>
```

# How To Configure

The filter  will use the following logger to enable/disable the capture of servlet events :

* com.ibm.service.entry.ServletEntryLogger : Logs only the servlet entry messagse from external sources.
* com.ibm.service.detailed.ServletLogger : Logs cross servlet request such as JSP insertions.

With a log level of FINE or lower, performance metrics will be captured.

With a log level of FINER or lower, performance metrics will be captured with the measured size of the result if it could be measured.
 
# How to Customize
The source code for the com.ibm.commerce.dynacache.filter.CachePerformanceFilter is included in the JAR.

The source includes utility code to fetch cache metrics from Dynacache (WebSphere specific caching mechanism) as well as utility code to print out the information on servlet request and responses.

For most application, customization will be required in order to :

* Correctly filter the servlet request that should be measured vs those that aren't necessary.
* Correctly identify the operation name based on the request URL, parameters and attributes.
* Correctly identify the operation parameters based on the request URL, parameters and attributes.
* Adjust the technique in use to measure the result size.