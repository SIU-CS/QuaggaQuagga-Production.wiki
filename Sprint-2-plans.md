## Sprint Goal : 
* Sprint planning meet to comeup with Product Backlog & Sprint Backlog
* Implement Functional Requirements left
* Look and feel of few requirements
* Make sure to maintain Modularity

## Product Backlog :         


|ID    | Functional Requirement               | User Stories             | Priority |
|------|-------------------------------       |--------------------------|----------|                            
| FR1 | [Data Input](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/5) | Story 2 | 1 |
| FR3 | [Searching](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/7) | Story 5, Story 6 | x |
| FR5 | [Multiple Column Data Display](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/9) | Story 10 | x |
| FR8 | [Sorting Multiselect Items](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/12) | Story 11 | x |
| FR9 | [Dynamic Resizing of Multiselect](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/13) | Story 12 | x |
| FR10 | [Styling](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/14) | Story 13 | x |
| FR12 | [On select/deselect notify Developer](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/16) | Story 14 | x |
| FR13 | [Popover Multiselect](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/17) | Story 15 | x |

## Sprint Backlog : 

| Story | Task   | Estimation | Assignee | Milestone |
|---|---|---|---|---|
|2| Task 4  - [CSV input](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/41) | 4 | Alyssa | Sprint 1|
|5| Task 11 - [Fuzzy searching](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/42) | 6 | Graham | Sprint 1|
|6| Task 12 - [Text searching](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/40) | 6 | Graham |Sprint 1|
|6| Task 13 - [Searching options](https://github.com/SIU-CS/QuaggaQuagga-Production/issues/33)  | 3 | Graham | Sprint 1|
|10| Task 17 - Multiple Column Data Display | |James | Sprint 2|
|11| Task 18 - Sorting Multiselect Items | |Indranil | Sprint 2|
|12| Task 19 - Dynamic Resizing of Multiselect | | James, Swathi| Sprint 2|
|13| Task 20 - Styling | 10| Alyssa| Sprint 2|
|14| Task 21 - On select/deselect notify Developer | |Indranil | Sprint 2|
|15| Task 22 - Popover Multiselect | 10 | Swathi| Sprint 2|
### FR1 - Data input  
### [Story 1 ](https://github.com/SIU-CS/JS-MultiSelect/issues/5):  
_As a_ web developer,  
_I want to_ be able to input standard Javascript data formats,  
_so that_ I don't have to restructure my data at runtime.   
       
**Acceptance Criteria:** 
 
Given that the multiselector accepts standard Javascript data formats  
	When the web developer is accepting data from the user
Then ensure that the multiselector accepts  JSON data,  a HTML node list or Javascript Array formatted data and should not modify data structures during processing and should output standardized data.
  
**Modules:** 
 
* [Javascript Array input](https://github.com/SIU-CS/JS-MultiSelect/issues/26)    
Estimation: 4 hours  
Swathi  
Status : Complete
* Javascript JSON input  
Estimation: 3 hours    
Indranil  
* HTML nodelist  
Estimation: 5 hours    
James  

### [Story 2](https://github.com/SIU-CS/JS-MultiSelect/issues/5):    
_As a_ web developer,  
_I want to_ be able to input text data formats,  
_So that_ I don't have to restructure my text data. 
 
**Acceptance Criteria:**
    
Given that the multiselector can accept text data formats  
	When the web developer is accepting data from the user  
    Then ensure that the multiselector accept  CSV text data or XML text data or HTML   text data or JSON text data and should not modify text data during processing
  
**Modules:**

* CSV input  
Estimation: 4 hours  
Alyssa  
* XML input  
Estimation: 6 hours  
Graham  
* [HTML text input ](https://github.com/SIU-CS/JS-MultiSelect/issues/27)     
Estimation: 4 hours  
Swathi  
Dependency: HTML Nodelist 
Status : Complete 

### FR4 - Multiple multiselectors on one page  
### [Story 3](https://github.com/SIU-CS/JS-MultiSelect/issues/8):   
_As a_ web developer,  
_I want to_ have multiple multiselects on one webpage,  
_So that_ the webpage is clear and understandable.  

**Acceptance Criteria:**  
* Given a web page is being developed/enhanced  
	When the web developer is implementing multiple multiselectors on one page  
Then ensure the data from one multiselect doesn’t appear in another multiselect  
* Given a web page is being developed/enhanced  
	When the web developer is implementing multiple multiselectors on one page  
Then ensure the configurations are separate for each multiselect component  
* Given a web page is being developed/enhanced  
	When the web developer is implementing multiple multiselectors on one page  
Then ensure the styles are separate for each multiselect component  

**Modules:**  
* Data cache  
Estimation: 3 hours  
James  
* Data cache interface  
Estimation: 6 hours  
James, Indranil  
Dependencies: Data cache  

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
Graham  

* Form output interface (on form submit)  
Estimation: 8 hours  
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
Estimation: 6 hours  
Alyssa  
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
Estimation: 6 hours  
Graham  
Dependencies: Data Cache Interface  
* Searching Options  
Estimation: 3 hours  
Indranil  
Dependencies: Fuzzy Searching, Text Searching, Data Cache Interface  


### FR2 - Nested Data  
### [Story 7 ](https://github.com/SIU-CS/JS-MultiSelect/issues/6):    
_As a_ user,  
_I want my_ data to be outlined under headings,  
_So that_ I can find the specific input I'm looking for under more a general heading  

**Acceptance Criteria:**

* Given the webpage contains nested data with expand and collapse buttons  
When the user clicks on either of these buttons  
Then ensure the user is able to expand or collapse headings to view/select items in it  
* Given the webpage contains nested data with multiple headings and  items in it  
When the user clicks the expand button of any heading  
Then ensure the items list is shaded differently from the heading  
* Given the webpage contains nested data with multiple headings and items in it  
When the user clicks the expand button of any heading  
Then ensure there is an indented layout, provided enough screen space  

**Modules:**

* Nested Data Display 
Estimation: 6 hours  
James  
Dependencies: Data Cache Interface  

### FR6 - Select all  
### [Story 8](https://github.com/SIU-CS/JS-MultiSelect/issues/10):   
_As a_ user,  
_I want to_ check the select all option,  
	_So that_ all the items listed will be auto checked with just one click  


**Acceptance Criteria:**  

* Given the web page contains a select all checkbox  
	When the user checks the select all option  
Then ensure all the items are auto checked  
* Given the web page contains a select all checkbox
	    And the select all is unchecked  
	When the user checks single/multiple items in the list  
Then ensure the select all checkbox remains unchecked if not all the items are checked  
* Given the web page contains a select all checkbox  
     And the select all is unchecked  
	When the user checks all the items in the list separately  
Then ensure the select all is auto checked   

**Modules:**

* [Select all checkbox](https://github.com/SIU-CS/JS-MultiSelect/issues/28)  
Estimation: 7 hours  
Swathi  
Dependencies: Nested Data Display, Data Cache Interface  
Status : Complete

### FR7 - Uncheck select all  
### [Story 9](https://github.com/SIU-CS/JS-MultiSelect/issues/11):    
_As a_ user,  
_I want to_ uncheck the select all option,  
	_So that_ all the items listed will be auto unchecked on just one click  

**Acceptance Criteria:**  

* Given the web page contains a select all checkbox  
	     And the select all is checked  
	When the user unchecks the select all option  
Then ensure that all the items are auto unchecked  
* Given the web page contains a select all checkbox  
	   And the select all is checked  
	When the user unchecks at least one item in the list  
Then ensure that the select all checkbox is auto unchecked  

**Modules:**

* [uncheck select all checkbox](https://github.com/SIU-CS/JS-MultiSelect/issues/29)  
Estimation: 7 hours  
Swathi  
Dependencies: Nested Data Display, Data Cache Interface
Status : Complete                      
