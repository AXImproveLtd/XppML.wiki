# Examples

The Select expression is executed on the database level, while the Filter is applied locally. The supported XPath language features differ differ substantially between these.

|XPath Select|XPath Filter|To find|
|--|--|--|
|`//val[@type="boolean" and .="true"]`|`//val[@type="boolean" and .="true"  and preceding-sibling::op[.="=="]]`|cases of ==true |
|`//call[method[.="error" and @domain="class" and @type="Global"]]/el[3]`|`|  |
|`//val[.="null"]`|  |All uses of **null** literal  |
|`//call[method[.="find" and @domain="table" and @type="CustTable"]]/el[2]/val`|  |Calls to CustTable::find having second parameter a constant  |
//st[kw="if" and not(bl)]
|``|  |  |
|``|  |  |

|``|  |  |
|``|  |  |
|``|  |  |
