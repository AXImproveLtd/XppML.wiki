# Examples

The Select expression is executed on the database level, while the Filter is applied locally. The supported XPath language features differ differ substantially between these.

|XPath Select|XPath Filter|To find|
|--|--|--|
|`//val[@type="boolean" and .="true"]`|`//val[@type="boolean" and .="true"  and preceding-sibling::op[.="=="]]`|cases of ==true |
|`//call[method[.="error" and @domain="class" and @type="Global"]]/el[3]`|`|Calls to the error method using 3rd parameter|
|`//val[.="null"]`|  |All uses of **null** literal  |
|`//call[method[.="find" and @domain="table" and @type="CustTable"]]/el[2]/val`|  |Calls to CustTable::find having second parameter a constant  |
|`//st[kw="if" and not(bl)]`|  |*if* statements not using *{}*|
|`/source/preamble[kw[.="void"] and count(def/el)=1]`|  |Methods which return void and take exactly one parameter|
|`//call/el[2]/val[.="true" and @type="boolean"]`|  |Every method called with second parameter being literal **true**|
|`//sql/var[@domain="table" and @type="CustTable"]`|  |Embedded sql statements using CustTable |

