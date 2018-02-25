## Project:
JS- MultiSelect is a term project for CS435 (Software Engineering) for Srping 2018

**Product Owner :** Amiangshu Bosu  
**Scrum Master  :** Swathi Kaluvakuri  
**Team Members  :** James Adam Wasson  
                Swathi Kaluvakuri  
                Graham Turner  
                Indranil Roy  
                Levsky Alyssa
## Purpose: 
The purpose of this wiki is to give a detailed description of the requirements for developing a backwards compatible JavaScript multiselect tool with a novel approach to data display; consolidating other freely available Multiselect features. 
## Functional Requirements:

**1. [FR1. Data Input](https://github.com/SIU-CS/JS-MultiSelect/issues/5):** The developer shall have a multiselect component on the screen that is labeled with a name. The developer shall reference the component by name and provide the data to be inputted into the multiselector. The data will then be stored under the name provided with a reference to the correct multiselector component that the data applies to.  

**2. [FR2. Nested Data](https://github.com/SIU-CS/JS-MultiSelect/issues/6):** Data can be nested within headings, as specified by the developer, when data is inputted into the system. When displayed, the data will be in a nested format that can either be differentiated in a flat layout (i.e. by color or shading) or in a indented layout. Headings may or may not be selectable, as specified by the developer.  

**3. [FR3. Searching Multiselect Items](https://github.com/SIU-CS/JS-MultiSelect/issues/7):** A search box shall be within the multiselect component. The user shall be able to type some text into the search box, and as the user is typing, the items in the MultiSelector list will be filtered. The developer shall be given the option to turn off this feature for a given multiselector.

**4. [FR4. Multiple Multiselectors on a single webpage](https://github.com/SIU-CS/JS-MultiSelect/issues/8):** If the developer chooses to, they can load multiple multiselects onto the screen with separate data, outputs, and configuration options. Each multiselect will have no effect on any other multiselect on the screen.

**5. [FR5. Multiple Column Data Display](https://github.com/SIU-CS/JS-MultiSelect/issues/9):** The multiselect will be able to expand to multiple columns when space permits it and the developer has turned this feature on.The maximum number of columns will be 3 but can range from 1 column to 3 depending on the space available. 

**6. [FR6. Select All option](https://github.com/SIU-CS/JS-MultiSelect/issues/10):** If the user checks the select all option ,the multi select component  shall auto check all the items listed under the heading.

**7. [FR7. Auto Uncheck Select All option](https://github.com/SIU-CS/JS-MultiSelect/issues/11):** If any item is unchecked with in a select-all checked list, the multi select component shall auto uncheck  the checkbox corresponding to the select-all option.

**8. [FR8. Sorting Multiselect Items](https://github.com/SIU-CS/JS-MultiSelect/issues/12):** The developer will have the option to sort multi select items alphabetically within the hierarchy of the multiselect. Each level of nesting will be sorted separately in order to maintain the nesting structure implemented by the developer.

**9. [FR9. Dynamic Resizing of the Multiselector](https://github.com/SIU-CS/JS-MultiSelect/issues/13):** The Multiselector will respond quickly to changes in the size of the web page’s display in order to maintain usability. The user will be able to continue to effectively use the Multiselector even when the display is made drastically smaller.

**10. [FR10. Styling](https://github.com/SIU-CS/JS-MultiSelect/issues/14):** The multiselect component will support easy styling options allowing configurable changes to colors of buttons, fonts, font sizes, nested data elements, hover over item styles, on select item styles, etc.

**11. [FR11. Dot notation data input](https://github.com/SIU-CS/JS-MultiSelect/issues/15):** The multiselect shall accept Data in the Dot Notation Comma separated format.

**12. [FR12. On Select/Deselect Notify Developer](https://github.com/SIU-CS/JS-MultiSelect/issues/16):** When a user selects a list item the developers web page should be notified of the change so as to keep track of what the user has or has not selected.

**13. [FR13. Popover Multiselector](https://github.com/SIU-CS/JS-MultiSelect/issues/17):** The multiselect component shall provide a facility to replace the traditional select box with a popover that will be visible over other components on the screen until the popover is closed.

**14. [FR14. On submit selected elements are returned](https://github.com/SIU-CS/JS-MultiSelect/issues/18):** When a user submits the form or web page the developer will be able to get the users selection choices. This will give the list elements in a standard data transfer format including the item groupings.

## Non-Functional Requirements:
**1. [NFR1. Browser Compatibility](https://github.com/SIU-CS/JS-MultiSelect/issues/19):** This project will be supporting browsers as stated here: “[https://www.w3counter.com/globalstats.php](https://www.w3counter.com/globalstats.php)”
The Multiselect shall support browsers that are supported by their parent company, e.g. Internet Explorer is supported by Microsoft for version(s) 11 and up “[https://www.microsoft.com/en-us/windowsforbusiness/end-of-ie-support](https://www.microsoft.com/en-us/windowsforbusiness/end-of-ie-support)”

**2. [NFR2. Web Component Compatibility](https://github.com/SIU-CS/JS-MultiSelect/issues/20):** The multiselect shall have no effect on the usefulness of any other major web component, framework, or API, e.g. JQuery, Angular, React, Google API, ect.

**3. [NFR3. Multiselect Load Time](https://github.com/SIU-CS/JS-MultiSelect/issues/21):** The multiselect component should load and display all data within 500ms of the page loading given the developer has enabled no option or implemented a restriction on the load speed of the given multiselect component.

**4. [NFR4. Scalability of the component](https://github.com/SIU-CS/JS-MultiSelect/issues/22):** The multiselect component shall be extendable, maintainable. Using a standard framework supported widely through the community. It shall be published under the MIT license to support increased awareness and continuous improvement of the framework and multiselect component.

**5. [NFR5. Multiselect Plug and Play](https://github.com/SIU-CS/JS-MultiSelect/issues/23):** The multiselect component shall facilitate easy installation without the need for any extra configurations. But will still allow for multiple configuration options for a more detailed set up.

**6. [NFR6. Website conformity](https://github.com/SIU-CS/JS-MultiSelect/issues/24):** The multiselect component will be able to blend in with a webpage in terms of color and fonts among other appearance elements of the site given some configurations by the developer. It will be unobtrusive and flow with most other web page components.

**7. [NFR7. Searching Accuracy](https://github.com/SIU-CS/JS-MultiSelect/issues/25):** The search bar shall have a configurable search accuracy to allow for increased search hit percentages in the case of a misspelled word or phrase. This options shall be configurable by the developer.