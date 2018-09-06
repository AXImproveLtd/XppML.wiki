The main form contains 4 tabs
# Review
Grid contains a Review items.
Collection: free text association, for filtering and management purposes. Not interpreted by software.
- Name
Name of the review item

- Project

The checkbox signalling the Review item has been created when AOT Project has been processed.

- Base

When empty means all XppML documents are taken into account when executing the XPath queries. When a Review is entered, the XPath queries are limited to methods listed in Base.
That allows you to have multiple nested Reviews, with queries in each one being simple, thus avoiding the need to write monstrous XPath queries. In SQL you'd call them 'materialized view'

- Last Executed

Date and time when query has been executed. Empty when no this query has been executed or one of the Base reviews got refreshed.

- Methods

Number or methods linked to Review - (those fulfilling both Select and Filter XPath queries).

- Results

Number of rows in the Results grid for Review

## Methods grid

The grid shows AOT paths of the methods fulfilling both Select and Filter XPath queries

## Conditions

This group contains three XPath conditions
### Select 
This XPath condition is applied at the database level, and is often used as preliminary selection. 
> Pay attention to the language features supported by MSSQL's implementation of XPath language 

### Filter
This XPath condition is applied on to of XppML methods retrieved using Select condition. Filter executed on AOS, using MSXML library. 
> XPath language features supported by MSXML library is broader than MSSQLs 

### Results
When the method fulfills both Select and Filter XPath queries, the Result XPath query is run against XppML document. The resulting nodeset is saved as Result lines and will appear on Results tab

# Source code
Tab shows the AOT current source of the method selected in Methods grid
# XML Source
Tab shows the XppXML document for method selected in Methods grid

# Results
The grid shows the XML Result of applying the Results XPath query to every method in Methods grid.

As the Results XPath query is applied on to of Select and Filter, there may be none or more than one result per each method. 


