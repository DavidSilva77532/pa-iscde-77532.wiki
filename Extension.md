The Extension point from this components allows others to:
* Add its own profile with a set of convention rules


**How to configure it?**

Plugin ID: pa.iscde.conventionchecker

ID: ConventionCheckerExtension

**Interface**

All possible rules are available as optional, only the profile name is required:

**Example configuration:**

* **profileName:** myProfile

* **variable:** v_[a-z]+

* **constant:** [A-Z]+

* **class:**

* **method:**

* **interface:**

* **parameter:** p_.*


The above will enable a new profile in the profile combo to be chosen.