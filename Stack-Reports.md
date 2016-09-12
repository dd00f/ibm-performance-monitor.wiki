Stack reports are produced for every unique operation produced by your system.

They are used to analyze what is to quickly analyze the performance of an operation and determine where the bottlenecks might be.

They are similar to light weight code profiling reports.

They are produced in text format and XML format.

The best way to read the XML report is to use a XML edition tool such as a browser or Notepad++, turn off word wrapping, and collapse all the XML, expanding only the nodes that are required. 

Here is a sample report :
```
  <stack duration="7186" name="Servlet : /shoppingCart" ... >
   <delta duration="3933"/>
   <stack duration="1989" name="Servlet : inventory.jsp" ... />
   <stack duration="1258" name="Servlet : cartItems.jsp" ... />
   <stack duration="4" name="Servlet : orderSummary.jsp" ... />
  </stack>
```

The report sample above can be read as :

* The servlet request for /shoppingCart took on average 7.1 seconds to execute
 * The "delta" nodes represent system idle time between requests. So 3.9 seconds were spent doing unmeasured operations.
* Among the 7.1 seconds, the 2 longest child operations are :
 * The inventory JSP at 1.9 seconds
 * The cartItems JSP at 1.2 seconds

The sack reports can be expanded further to display all the child operations that were performed, as long as the proper data was captured.
 
Using this information, if we determine that the performance of an operation is inadequate, we can quickly narrow down where we should spend our time optimizing our results.
 