AspectJ makes it easy to instrument existing code with minimal changes.

You can specify which Java Logger should be used in each measurement point, or you can let the instrumentation pick a Logger that matches the name of your class. This is built on top of the standard Java Util Logging infrastructure. To select between those two options, you can use the methods :

* com.ibm.logger.TraceUtilities.traceAndMeasureJoinPointWithLogger : to select your logger
* com.ibm.logger.TraceUtilities.traceAndMeasureJoinPoint : to use the automatically selected logger.

Note : Constructors use a different instrumentation method :

* com.ibm.logger.TraceUtilities.traceAndMeasureConstructorJoinPointWithLogger : to select your logger
* com.ibm.logger.TraceUtilities.traceAndMeasureConstructorJoinPoint : to use the automatically selected logger.

## Sample

```
	@Around("execution(* my.sample.ClassName.*(..))")
	public Object aroundService(ProceedingJoinPoint point) throws Throwable {

		boolean printReturnValue = true;
		Level sizeLevel = Level.FINER;
		boolean secure = false;
		String prefix = "Operation : ";
		Logger serviceLogger = Logger.getLogger("my.logger.ClassName");

		return com.ibm.logger.TraceUtilities
				.traceAndMeasureJoinPointWithLogger(point, sizeLevel, secure,
						serviceLogger, prefix, printReturnValue);
	}
```

In this example, all the methods of the class "my.sample.ClassName" will be instrumented.

**Parameters**

* **gatherSizeLevel** : Logging level at which the returned value of the function should be measured. Note : Measuring the size of the returned value will be done by converting the returned value to a string and measuring the length of the string.
* **secure** : Is the method secure ? If so, both the arguments and the return value will be masked when printing trace logs.
* **logger** : The logger to use.
* **prefix** : Prefix append to the operation name. For instance, with a prefix of "Operation : ", the method "sample.MyClass.test()" will result in an operation name of : "Operation : sample.MyClass.test()"
* **printReturnValue** : Option to print the returned value in the trace logs. The returned value isn't printed when this option is set to false.

Here is a sample applied to measure a Constructor :

```
	@Around("execution(com.ibm.logger.FakeClassWithAspect.new(int))")
	public Object aroundConstructorWithLogger(ProceedingJoinPoint point)
			throws Throwable {
		boolean printReturnValue = true;
		Level sizeLevel = Level.FINER;
		boolean secure = false;
		String prefix = "Operation : ";
		Logger serviceLogger = Logger.getLogger("my.logger.ClassName");
		return TraceUtilities.traceAndMeasureConstructorJoinPointWithLogger(
				point, sizeLevel, secure, serviceLogger, prefix,
				printReturnValue);
	}
```

## Masking Secure Parameters

Some method parameters are considered secure and should never be printed in trace logs. There are two ways to handle this scenario : 

1. Store the parameters in classes that hide sensitive information in their "toString" method.
2. Use the com.ibm.logger.trace.Print annotation to identify which parameter is sensitive and how to print them.

The Print Annotation offers four different print modes :

* PrintMode.FULL : Displays the parameter using the toString method.
* PrintMode.HASH : Display the parameter using the hashCode method.
* PrintMode.MASK : Use a masked value of "********".
* PrintMode.NO_DISPLAY : Use an empty string of "".

```
import com.ibm.logger.trace.Print;
import com.ibm.logger.trace.PrintMode;

...

    @Print( PrintMode.MASK )
    public String methodWithTrace( 
    		@Print( PrintMode.FULL ) String arg1, 
    		@Print( PrintMode.HASH ) String arg2, 
    		@Print( PrintMode.MASK ) String arg3, 
    		@Print( PrintMode.NO_DISPLAY ) String arg4 ) {
        return "Hello world3";
    }

```
