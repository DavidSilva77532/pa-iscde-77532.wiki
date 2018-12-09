The Extension point from this components allows other to:
* Add buttons, labels and other components to the view with the behaviour they want.
* Change/Use the current rules as pleased

**How to configure it?**

Plugin ID: pt.iscte.pidesco.MyPlugin

ID: checkerExt

**Interface**

All possible rules access values are defined in the spec of the interface.

```java
package pa.iscde.conventionchecker.ext;

import java.util.ArrayList;
import java.util.Map;

import org.eclipse.swt.widgets.Composite;

public interface ConventionCheckerExt {

	/**
	 * Rule types available to access the rule table.
	 * Each one maps to a key of the rule Map
	 */
	String VARIABLE = "Variable";
	String CONSTANT = "Constant";
	String CLASS = "Class";
	String METHOD = "Method";
	String INTERFACE = "Interface";
	String PARAMETER = "Parameter";
	
	/**
	 * Allows others to change the convention checker view. They can add objects as pleased.
	 * They also have access to the regex rules
	 * 
	 * @param area of the component
	 * @param rules of the convention checker. Use one of the options available in this interface spec (Rule types)
	 */
	public void changeView(Composite area, Map<String, String> rules);
	
	/**
	 * Faz sentido ser ponto de extensao? I guess not
	 */
	public void getErrors(ArrayList<LogExt> errors);
}

```

**Example**

Example usage to add a new button to do something and to reset all rules defaulting the variable rule only:

```java
package pt.iscte.pidesco.demo.ext;

import java.util.ArrayList;
import java.util.Map;

import org.eclipse.swt.SWT;
import org.eclipse.swt.events.SelectionAdapter;
import org.eclipse.swt.events.SelectionEvent;
import org.eclipse.swt.widgets.Button;
import org.eclipse.swt.widgets.Composite;
import org.eclipse.swt.widgets.Label;

import pa.iscde.conventionchecker.ext.ConventionCheckerExt;
import pa.iscde.conventionchecker.ext.LogExt;

public class TestAction implements ConventionCheckerExt {

	@Override
	public void changeView(Composite area, Map<String, String> rules) {
		// Clean all rules
		for (String key : rules.keySet()) {
			rules.put(key, "");
		}
		
		// specifically only add rule for variables
		rules.put(ConventionCheckerExt.VARIABLE, "v_[a-z]+");

		Button b = new Button(area, SWT.PUSH);
		b.setText("Click to do something");
		b.addSelectionListener(new SelectionAdapter() {
			@Override
			public void widgetSelected(SelectionEvent e) {
				//Add some logic to the button
				new Label(area, SWT.NONE).setText("Do something");
				area.layout();
			}
				
		});
	}

	@Override
	public void getErrors(ArrayList<LogExt> errors) {
		// TODO Auto-generated method stub
		System.out.println(errors.get(0).getFilePath());
	}
}
```

