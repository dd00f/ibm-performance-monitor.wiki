If requests are executed by running parts across multiple servers, the stack reports produced will be isolated to each request part.

To work around this problem, custom code is required in order to propagate the parent request ID across the servers.

For instance, before posting a HTTP request to another server, your code could add a HTTP header such as :

OPERATION-ID=123123

On the receiving end, the other server could implement a servlet filter to intercept the request, read the header, and set the parent operation ID.

Sample code for the servlet filter :

```
    public static void readParentOperationID(HttpServletRequest request) {
        String header = request.getHeader("OPERATION-ID");
        if (header != null) {
            try {
                long parentID = Long.parseLong(header);
                OperationMetric.setThreadParentOperationIdentifier(parentID);
            } catch (Exception ex) {
                // log the exception
            }
        }
    }
```

You may also use the API to add the current operation ID header to an outbound request as well as the API to read the operation ID from an inbound request.

``com.ibm.commerce.cache.CacheUtilities.updateOperationParentIdentifierFromHeader( HttpServletRequest httpServletRequest )``


