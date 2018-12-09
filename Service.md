Additional to the Extension Point, there is also a Service available.
This service allows users to get all convention errors for: 
* all files parsed; 
* or for just for a specific file;

**Example Service usage:**

```java

// get the service
ServiceReference<ConventionCheckerService> serviceReference = context.getServiceReference(ConventionCheckerService.class);
ConventionCheckerService test = context.getService(serviceReference);
	
// loop through the convention errors	
for(LogExt l : test.getConventionErrors()) {
	System.out.println(l.getValue() + " file: " + l.getFilePath());
}

```

The above service uses the LogExt interface, which is the object with each convention error information, which is defined by:

```java

package pa.iscde.conventionchecker.service;

public interface LogExt {
	
	/**
	 * @return the string associated with the variable that failed the convention check
	 */
	public String getValue();
	
	/**
	 * @return the offset position in the file
	 */
	public int getPosition();
	
	/**
	 * @return the error message displayed in the editor
	 */
	public String getMessage();
	
	/**
	 * @return the line in the file
	 */
	public int getLine();
	
	/**
	 * @return the complete file path of the file that has this convention error
	 */
	public String getFilePath();

}

```