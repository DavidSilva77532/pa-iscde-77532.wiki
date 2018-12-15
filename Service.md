Additional to the Extension Point, there is also a Service available.
This service allows users to get all convention errors for: 
* all files parsed; 
* or just for a specific file;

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


The service interface has 2 methods available, defined as below:

```java

public interface ConventionCheckerService {

	/**
	 * Get all convention errors
	 * 
	 * @return an array with all the errors
	 */
	ArrayList<LogExt> getConventionErrors();

	/**
	 * Get all convention errors from a specific file
	 * 
	 * @param p_filePath Absolute path to the file we want to get the errors from
	 * @return an array with all the errors from the specified file
	 */
	ArrayList<LogExt> getFileConventionErrors(String p_filePath);
}

```

The above might be useful when we want to get the errors in a "one off" way, for example to generate some extract.
In case we want to keep our plugin updated every time there is a change, then there is also a convention checker listener interface that can be implemented and added to the service:

```java

public interface ConventionCheckerListener {

	/**
	 * Sends the convention errors each time the processing finishes
	 * 
	 * @param conventionErrors all the errors found in the current processing
	 */
	void checkingFinished(ArrayList<LogExt> conventionErrors);

}

```

**Example Listener usage:**

Listener implementation:

```java

public class listener implements ConventionCheckerListener {

	@Override
	public void checkingFinished(ArrayList<LogExt> conventionErrors) {
		for(LogExt l : conventionErrors) {
			System.out.println(l.getValue() + " file: " + l.getFilePath());
		}
		
	}

}

```

Registering the new listener:

```java

public class Activator implements BundleActivator {
	/*
	 * (non-Javadoc)
	 * @see org.osgi.framework.BundleActivator#start(org.osgi.framework.BundleContext)
	 */
	public void start(BundleContext bundleContext) throws Exception {
		// get the service
		ServiceReference<ConventionCheckerService> serviceReference = bundleContext.getServiceReference(ConventionCheckerService.class);
		ConventionCheckerService test = bundleContext.getService(serviceReference);
		
		listener l = new listener();
		test.addListener(l);
	}
}

```