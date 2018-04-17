## How to add a new attribute?

1. Go to **Admin** > **Metadata Setup**
2. Select any project from drop-down list.
3. Click **New Attribute**
4. Set new attribute name
> Use comma(,) as delimiter to load multiple values
5. Select **Data Type** 
> **date**, **file**, **string**, **float**, **int** and **url** are pre-defined data types.
6. Click **Add**

## How to add a new event type?

1. Go to **Admin** > **Metadata Setup**
2. Select any project from drop-down list.
3. Click **New Event Type**
4. Set new event name
5. Click **Add**

## Event Meta Attributes column definitions

**Label:** Set a new value if you want to display attribute with a different label.  
**Active:** Uncheck if the attribute is not used anymore.  
**Required:** Check if the attribute is required.  
**Sample Required:** Check if a sample is required to submit this attribute.  
**Default Options:** Input options can be customized into a drop-down, multi-select drop-down, checkbox, radio buttons, and data lists. See [Input Types and Validation](#input-types-and-validation) for detailed explanation.  
**Desc:** Description of attribute. This will be displayed as a tool-tip.  
**Value Length:** Maximum length allowed for the value.  
**Ontology:** Set ontology options for the attribute. Start typing to see the list of related options.  
**Project Metadata:** Check if the attribute is project level metadata.  
**Sample Metadata:** Check if the attribute is sample level metadata.  
**Pos:** Attribute order for the event.  

## Input Types and Validation

Users can configure fields as free-form ‘string’ (or text), ‘date’, ‘integer’, and numbers where only data types will be validated. Users also have the option to customize the input type style based on field input requirements. Input types can be customized into a drop-down, multi-select drop-down, checkbox, radio buttons, and data lists. Input style lets users provide allowed values in a drop-down, multi-select drop-down, radio-buttons and ontology list. Users can also customize the input type using special annotation tags.  All input type annotations are enclosed in curly braces ‘{}’, followed by a keyword and the data. Below are some of the input types available for field annotation.

**Radio Button:** For the radio button input style, the “radio” annotation keyword is used, and all radio values are enclosed in parentheses.
```
{radio(Submitted;Published;Not required)}
``` 
**Drop-down:** For the drop-down input style, the “dropdown” annotation keyword is used, and all drop-down values are enclosed in parentheses.
```
{dropdown(Waiting for sample;Received;Sequencing;Analysis;Submitted;Completed;Deprecated)}
 ```
**Multi-select Drop-down:** The “multi-dropdown” annotation keyword is used to invoke the multi-select drop-down input style where all drop-down values are enclosed in parentheses.
```
{multi-dropdown(454;Helicos;Illumina;IonTorrent;Pacific Biosciences;Sanger;SOLiD;OTH-)}
 ```
**Read-only:** For the read-only input style, the “ReadOnly” keyword is used, followed by the default value text.
```
{ReadOnly:NA}
 ```
**Regular expression-based validator:** The user can specify Java regular expressions to validate data field values. To use regular expressions in OMeta, the “RegEx” keyword is used followed by the desired regular expression.
```
{RegEx([ACTG]*)} 
```
**Custom validator:** For the custom validator input style, the “validate” annotation keyword is used and is followed by the custom validator Java class and method name.
```
 {validate:DataValidator.checkFieldUniqueness}
 ```
**Dictionary:** For the dictionary input dropdown, the “Dictionary” annotation keyword is used, followed by the dictionary name. The dictionary can also be set-up with parent and child relationships with cascading dependencies that allows the dependent child field to be filtered based on a selected parent field value. In the second example below, city list can be filtered based on the selected state.
```
{Dictionary:State}
{Dictionary:city,Parent:State}
```
