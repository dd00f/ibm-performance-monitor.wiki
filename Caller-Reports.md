In the scenario where an operation seems to be executed too many times on a system, the caller reports are there to help analyze who where the operations responsible for the calls.

Below is a sample caller report that shows an operation (JDBC Select * From User)  that is executed 120 times during a test.

```
<caller call-count="120" average-call-count="1.00" operation-name="JDBC Select * From User" ... >
 <caller call-count="20" average-call-count="2.00" operation-name="Servlet : userInfo.jsp" ... />
 <caller call-count="100" average-call-count="10.00" operation-name="Servlet : userSummary.jsp" ... >
  <caller call-count="10" average-call-count="1.00" operation-name="Servlet : homePage.jsp" .../>
 </caller>
</caller>
```

We can dig down further to figure out that one operation in particular 

Servlet : userInfo.jsp was responsible for 20 of those calls. On average, one call to this JSP generated 2 calls to the SQL we measured.

Servlet : userSummary.jsp was responsible for 100 of those calls. On average, one call to this JSP generated 10 calls to the SQL we measured.

Servlet : homePage.jsp was responsible for 10 calls to Servlet : userSummary.jsp. On average, one call to this JSP generated 10 calls to the SQL we measured.

com.ibm.commerce.catalog.facade.datatypes.impl.GetCatalogEntryTypeImpl was called 6 times, executing the  (SELECT from CATALOG) operation an average of 12 times per call.
