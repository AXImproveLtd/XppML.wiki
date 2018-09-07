# Generate XppML

Use the **Process project objects into xml** menu item to process the content of either a Private or a Public project.

> All objects contained in the project need to compile without errors. Warnings and BP issues are allowed. Objects which have syntax errors will be excluded and reported. 

# Reviewing

 
## Review form

![Main form](https://preview.ibb.co/fbkjze/Xpp_ML_Main_Form.png)

# Xpath expression

Grid contains the Review items and their associated methods.

**Fields**
- Collection: Free text association, for filtering and management purposes. Not interpreted.
- Name: Name of the review item
- Project: The checkbox signalling the Review item has been created once the AOT Project has been processed.
- Base: When empty this means that *all* XppML documents are taken into account when executing the XPath queries. When a Review is entered, the XPath queries are limited to the methods listed in Base.
This allows you to have multiple nested Reviews, with queries in each one being simple, thus avoiding the need to write monstrous XPath queries. In SQL you'd call them a 'materialized view'
- Last Executed: Date and time when the query has been executed. Empty when the query has not been executed or one of the Base reviews got refreshed.
- Methods: Number or methods linked to Review - (those fulfilling both Select and Filter XPath queries).
- Results: Number of rows in the Results grid for Review

### Methods grid

The grid shows the AOT paths of the methods fulfilling both the Select and the Filter XPath queries

## Conditions

This group contains three XPath conditions
### Select 
This XPath condition is applied at the database level, and is often used as the preliminary selection. 
> Pay attention to the language features supported by MSSQL's implementation of XPath language 

### Filter
This XPath condition is applied on top of the XppML methods retrieved using Select condition. Filter executed on AOS, using MSXML library. 
> XPath language features supported by MSXML library is broader than MSSQLs 

### Results
When the method fulfills both the Select and Filter XPath queries, the Resulting XPath query is run against the XppML document. The resulting nodeset is saved as Result lines and will appear on the Results tab

## Tree View allows you to see the dependencies by Base.

At times it may be easier to find a Review in a tree-like structure instead of unraveling chains of dependencies using the grid

# Source code
Tab shows the AOT's current source of the method selected in Methods grid
# XML Source
Tab shows the XppXML document for the method selected in Methods grid

# Results
The grid shows the XML Result of applying the Results XPath query to every method in the Methods grid.

As the Results XPath query is applied on top of the Select and Filter, there may be none; or more than one result per each method. 


