## In this document we will be defining the standard Internal Data Structure for the project

***

### At the highest level we have an object of JS Multiselects

The name of the individual multiselect is the key and all individual data is stored by this key 

Object Layout:<br/>
<pre>{
     "Name Of Multi-select 1": {
         Data: (as defined below),
         Settings: (Settings defined by the user),
         Element: (A Jquery Element)
     }, 
     "Name Of Multi-select 2": {
         Data: (as defined below),
         Settings: (Settings defined by the user),
         Element: (A Jquery Element)
     }, 
     .
     .
     .
     "Name Of Multi-select N":  {
         Data: (as defined below),
         Settings: (Settings defined by the user),
         Element: (A Jquery Element)
     }
}</pre>

***

### Each multiselect will have a unique ID

Each ID is like follows<br/>
id = "JS_Multiselect-" + (Name of Multiselect)

***

### The internal storage of the displayed data

<pre>{
    "Item 1": "Value of Item 1",
    "Item 2": {
        "@value": "Value of Item 2",
        "Item 2,1": "Value of Item 2,1"
    },
    "Item 3": {
        "Item 3,1": "Value of Item 3,1"
    }
    "Item 4": {
        "@value": "Value of Item 4"
    }
}</pre>

#### Explanation of what this means
<pre>
"Item 1" - A selectable item at level 1 with name="Item 1"
"Item 2" - A Selectable header at level 1 with name="Item 2"
    "Value" - The Value returned when Header 2 is selected // currently not an option
    "Item 2,1" - A selectable item at level 2 with name="Item 2,1"
"Item 3" - A NON-Selectable header at level 1 with name="Item 3" (Non selectable because it has no value)
    "Item 3,1" - A selectable item at level 2 with name="Item 3,1" (Nested within a Non-Selectable header)
"Item 4" - A selectable item at level 1 with name="Item 4", the value is not specified directly, but within the nested  object
</pre>


