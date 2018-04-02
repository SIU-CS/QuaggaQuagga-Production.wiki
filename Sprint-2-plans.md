## Sprint Goal : 
* Sprint planning meet to comeup with Product Backlog & Sprint Backlog
* Implement Functional Requirements left
* Look and feel of few requirements
* Make sure to maintain Modularity

## Product Backlog :         


|ID    | Functional Requirement               | User Stories             | Priority |
|------|-------------------------------       |--------------------------|----------|                            
| FR1 | [Data Input](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/5) | Story 2 | 1|
| FR14 | [Data Output](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/18)                         | Story 4 | 2 | 
| FR3 | [Searching](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/7) | Story 5, 6, 16 | 3 |
| FR5 | [Multiple Column Data Display](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/9) | Story 10 | 4 |
| FR8 | [Sorting Multiselect Items](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/12) | Story 11 | 8 |
| FR9 | [Dynamic Resizing of Multiselect](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/13) | Story 12 | 5 |
| FR10 | [Styling](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/14) | Story 13 | 9 |
| FR12 | [On select/deselect notify Developer](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/16) | Story 14 | 7 |
| FR13 | [Popover Multiselect](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/17) | Story 15  | 6 |

## Sprint Backlog : 

| Story | Task   | Estimation | Assignee |
|---|---|---|---|
|2| Task 4  - [CSV input](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/41) | 4 | Alyssa | 
|4| Task 9  - [Javascript output interface](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/39) | 2 | James |
|5| Task 11 - [Fuzzy searching](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/42) | 4 | Graham | 
|6| Task 12 - [Text searching](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/40) | 4 | Graham |
|16| Task 13 - [Searching options](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/33)  | 4 | Graham | 
|10| Task 17 - [Multiple Column Data Display](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/65) |10 |James | 
|11| Task 18 - [Sorting Multiselect Items](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/66) | 10|Indranil | 
|12| Task 19 - [Dynamic Resizing of Multiselect](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/67) |10 | James, Swathi| 
|13| Task 20 - [Styling](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/68) | 10| Alyssa| 
|14| Task 21 - [On select/deselect notify Developer](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/69) | 4|Indranil | 
|15| Task 22 - [Popover Multiselect](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/70) | 10 | Swathi|
|15| Task 23 - [Popover Multiselect with Searching](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/71) | 6 | Swathi|  

### FR1 - Data input  
### [Story 2](https://github.com/SIU-CS/JS-MultiSelect/issues/5):    
_As a_ web developer,  
_I want to_ be able to input text data formats,  
_So that_ I don't have to restructure my text data. 
 
**Acceptance Criteria:**
    
Given that the multiselector can accept text data formats  
	When the web developer is accepting data from the user  
    Then ensure that the multiselector accepts  CSV text data and should not modify text data during processing
  
**Modules:**

* CSV input  
Estimation: 4 hours  
Alyssa  

### FR14 -Data output  
### [Story 4 ](https://github.com/SIU-CS/JS-MultiSelect/issues/18):   
_As a_ web developer,  
_I want to_ be able to get the users selection choices when submitted,  
_So that_ the form/webpage can transmit or use the data  

**Acceptance Criteria:**  

* Given a multiselector is used by a user on a web page  
When the selection is submitted  
Then ensure the selected data be output in standard JSON format  
* Given a multiselector is used by a user on a web page  
When the selection is submitted  
Then ensure the selected data should be submittal using HTML form  

**Modules:**  

* Javascript output interface  
Estimation: 2 hours  
James  

### FR3 - Searching  
### [Story 5 ](https://github.com/SIU-CS/JS-MultiSelect/issues/7):   
_As a_ web developer,  
_I want to_ be able to turn searching on/off,  
_So that_ my webpage has a cleaner look  

**Acceptance Criteria:**  

* Given a web page is being developed/enhanced  
	When the web developer is building the search list functionality   
Then ensure the ability to set searching on/off at runtime is being implemented    
* Given a web page is being developed/enhanced  
	When the web developer is building the search list functionality  
Then ensure fuzzy/fault tolerant searching is being implemented if supported by the browser  

**Modules:**

* Fuzzy Searching  
Estimation: 4 hours  
Graham  
Dependencies: Data Cache Interface  

### [Story 6 ](https://github.com/SIU-CS/JS-MultiSelect/issues/7):    
_As a_ user,  
_I want to_ be able to search the multiselect item list,  
_So that_ I can find the item I am looking for more easily
  
**Acceptance Criteria:**

* Given the web page contains a search bar  
	When the user inputs a search string  
Then ensure to display only those items that has an exact match in the content searched   
        And other unmatched items are filtered out    
* Given the web page contains a search bar  
	When the user inputs a search string  
Then ensure fuzzy search will render results even if the correspondence between the   
input string and the search list is less than 100%  

**Modules:**

* Text Searching    
Estimation: 4 hours  
Graham  
Dependencies: Data Cache Interface  


### [Story 16 ](https://github.com/SIU-CS/JS-MultiSelect/issues/33):    
_As a_ developer,  
_I want to_ give users of the multiselect multiple searching options,  
_So that_ they can more accurately decide how the searching goes
  
**Acceptance Criteria:**

* Given the web page contains a search bar  
	When the developer wants to specify the accuracy and type of searching capability
Then ensure that the user searches under the conditions specified by the developer


**Modules:**

* Searching Options  
Estimation: 4 hours  
Graham  
Dependencies: Fuzzy Searching, Text Searching, Data Cache Interface

### FR5 - Multiple Column Data Display
### [Story 10](https://github.com/SIU-CS/JS-MultiSelect/issues/65):    
_As a_ user, <br>
_I want_ multiple column data display, <br>
_So that_ I can see more clearly all of the options provided by the multiselect.
 
**Acceptance Criteria:**
    
* Given the multiselect contains nested data with expand and collapse buttons
When the user clicks on either of these buttons
Then ensure the user is able to expand or collapse headings to view/select items in it  

* Given the multiselect contains nested data with multiple headings and items in it
When the user clicks the expand button of any heading
Then ensure there is no confusion about which heading those items belong to
	
**Modules:**

* Multiple Column Data Display<br>
Estimation: 10 hours<br>
Developer: James<br>
Dependencies: Sprint 1 (Completed)

### FR8 - Sorting Multiselect Items
### [Story 11](https://github.com/SIU-CS/JS-MultiSelect/issues/66):    
_As a_ user,<br>
_I want_ sort data,<br>
_So that_ I can find the items I need easily
 
**Acceptance Criteria:**
    
* Given the multiselect contains nested data
When sorting is enabled
Then ensure the data is sorted by heading first then by items under the heading 

* Given the multiselect contains data
When sorting is enabled
Then ensure the data sorting options below can be selected by the developer:
    * Sort alphabetically
    * Sort Numerically
    * Developer defined sort
	
**Modules:**

* Sorting Multiselect Items<br>
Estimation: 10 hours<br>
Developer: Indranil<br>
Dependencies: Sprint 1 (Completed)

### FR10 - Styling  
### [Story 13 ](https://github.com/SIU-CS/JS-MultiSelect/issues/10):   
_As a_ web developer,  
_I want to_ have the multiselector be styled primarily with CSS,  
_So that_ it has fewer dependencies. 

**Acceptance Criteria:**  

* Given that the multiselector is styled 
	When the web developer drops in the multiselector   
Then ensure there are fewer dependencies on bootstraps    

**Modules:**

* CSS Styling 
Estimation: 10 hours  
Alyssa

### FR12 - On select/deselect notify Developer
### [Story 14](https://github.com/SIU-CS/JS-MultiSelect/issues/69):    
_As a_ developer,<br>
_I want_ to be notified when a user selects/deselects and item,<br>
_So that_ I can design a responsive web page
 
**Acceptance Criteria:**
    
* Given the multiselect contains data<br>
When the user selects/deselects and item<br>
Then ensure the selected items information is transferred to the developer
	
**Modules:**

* On select/deselect notify Developer<br>
Estimation: 4 hours<br>
Developer: Indranil<br>
Dependencies: Sprint 1 (Completed)

### FR13 - Popover Mutiselect  
### [Story 15](https://github.com/SIU-CS/JS-MultiSelect/issues/70):    
_As a_ user,  
_I want to_ use the Popover Multiselect,  
_So that_ I can select items that are pre-populated with better User Interface
 
**Acceptance Criteria:**
    
* Given the web page contains a Popover Multiselect   
When the user clicks the select bar    
Then ensure that the all the items are popped over  

* Given the web page contains a Popover Multiselect     
And all the items are popped over  
When user clicks an item   
Then ensure that the item is added to the select bar

* Given the web page contains a Popover Multiselect     
And all the items are popped over  
When user clicks (selects) multiples items   
Then ensure that all the selected items are added to the select bar

* Given the web page contains a Popover Multiselect     
And all the selected items are added to the select bar
When user deselects items by clicking X   
Then ensure that all the deselected items are removed from the select bar

* Given the web page contains a Popover Multiselect   
When the user clicks the select bar 
And inputs any search string   
Then ensure that only those items that has an exact match in the content searched are popped over  
	
**Modules:**

* Popover  
Estimation: 10 hours  
Swathi

* Popover with search enabled  
Estimation: 6 hours  
Swathi  
Dependencies: Sprint 1 , Searching, Sorting  

**Wireframe for Popover Multiselect**  
![Popover Mulyiselect](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/C3b6810fb21e977e3ea4ff8995a8bb336/projects/D59488a12a0fd5f3b6262fe1a441ab1c9/pages/5f2aab4022ec446e96043ade7fbd2793/image/5f2aab4022ec446e96043ade7fbd2793.png)