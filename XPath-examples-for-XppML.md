# Examples

The Select expression is executed by the database engine, while the Filter expression is executed on AOS using AX's embedded MSXML library. The supported XPath language features differ substantially between these. 

For example MSSQL supports very limited set of axes. To be able to use location axes like _preceding-sibling_ the Filter clause has been added.

|XPath Select and Filter|To find|
|--|--|
|`//val[@type="boolean" and .="true"]` <br/><br/> Filter: `//val[@type="boolean" and .="true"  and preceding-sibling::op[.="=="]]`|cases of ==true |
|`//call[method[.="error" and @domain="class" and @type="Global"]]/el[3]`|`|Calls to the error method using 3rd parameter|
|`//val[.="null"]`|All uses of **null** literal  |
|`//call[method[.="find" and @domain="table" and @type="CustTable"]]/el[2]/val`|Calls to CustTable::find having second parameter a constant  |
|`//st[kw="if" and not(bl)]`|  |*if* statements not using *{}*|
|`/source/preamble[kw[.="void"] and count(def/el)=1]`|Methods which return void and take exactly one parameter|
|`//call/el[2]/val[.="true" and @type="boolean"]`|Every method called with second parameter being literal **true**|
|`//sql/var[@domain="table" and @type="CustTable"]`|Embedded sql statements using CustTable |
|`//st[kw[.="for" or .="while"]]//sql`|**for** and **while** loops containing the embedded sql statements.
|`//st[kw[.="for" or .="while"]]//call[method[@domain="table"]]` <br/><br/> Filter: `//st[kw[.="for" or .="while"]]//call[method[@domain="table"] and preceding-sibling::op[.="::"]]`|All calls to table static methods made inside the **for** and **while** loops|