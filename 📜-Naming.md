## Common

Common naming covers the basic meaning of the TF package.

* **traceFabric** - fucntion that will process data and make it **traceable**
* **tracedFabric** - data that is **traced** by **traceFabric**
* **tracedValue** - array or object inside of **tracedFabric**. Can be inside of other **tracedValues**

- **mutation** - single change inside of **tracedFabric** of **tracedValue**
- **trace** - array of **mutations**

* **mutationCallback** - function that will be triggered when **mutation** happens

## Core functionality

* **sender** - **tracedFabric** that contains inside of another **tracedFabric** *(receiver)*
* **receiver** / **subscriber** - **tracedFabric** that will receive **mutations** from nested **senders**

* **metadata** - data that is used for indexing **tracedValues**. Contains:
	* **tracedFabric** reference - reference to the **tracedFabric** that contains value with current **metadata**, no mater how deep it is nested
	* parent reference - reference to **tracedValue** that contains value with current **metadata**. Can be empty if value is contained inside **tracedFabric**
	* key - indicates the key to access value with current **metadata** in *parent reference* or *tracedFabric reference* if previous does not exists
