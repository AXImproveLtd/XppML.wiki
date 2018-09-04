> The choice of tags has been influenced with simplicity and clarity rather than formal correctness.

> Each token of the source method (except comments, whitespace and line breaks) is represented in the XppML document, so text extraction produces X++ source identical to the original.


# Basic XppML document layout
```xml
<source>
   <preamble>
      <def>type method (parameters*,...)</def>
   </preamble>
   {
      <bl>
         ...
      </bl>
   }
</source>
```


# X++ syntax elements and their corresponding XppML tags.

|X++|XppML|Description|
|--|--|--|
|`keyword`| &lt;kw&gt;`keyword`&lt;/kw&gt; <br><br>**_Example:_**<br>&lt;kw&gt;break&lt;/kw&gt; | **kw** tag encloses all keywords|
|||
|{`...`}|**{** &lt;bl&gt;`...`&lt;/bl&gt;  **}** <br><br>**_Example:_**<br>&lt;bl&gt;&lt;st&gt;&lt;kw&gt;break&lt;/kw&gt;;&lt;/st&gt;&lt;/bl&gt;| **bl** tag encloses statements inside the curly brackets|
|||
|`literal`|&lt;val type="..."&gt;`literal`&lt;/val&gt; <br><br>**_Example:_**<br>&lt;val type = "int"&gt;1&lt;/val&gt;|**val** tag is used to mark all types of literals- numbers, strings, dates, null, etc|
|||
|`variable`|&lt;var domain="..." type = "..."&gt;`variable`&lt;/var&gt; <br><br>**_Example:_**<br>&lt;var domain="basic" type = "int"&gt;num&lt;/var&gt;|**var** tag denotes the reference to the variable|
|||
|`operator`|&lt;op&gt;`operator`&lt;/op&gt; <br><br>**_Example:_**<br>&lt;op&gt;+=&lt;/op&gt; |**op** tag wraps every X++ operator|
|||
|`variable` = `expression`|&lt;var domain="..." type="..."&gt;`variable`&lt;/var&gt;&lt;assign&gt;&lt;op&gt;`operator`&lt;/op&gt;&lt;el&gt;`expression`&lt;/el&gt;&lt;/assign&gt; <br><br>**_Example:_**<br>&lt;var domain = "basic" type="int"&gt;n&lt;/var&gt;&lt;assign&gt;&lt;op&gt;=&lt;/op&gt;&lt;el&gt;<val type="int"&gt;1&lt;/var&gt;&lt;/el&gt;&lt;/assign&gt;|**assign** tag is put just after the **var** to denote the assignment. It also has **op** for operation and **el** for expression.| "int"&gt;n&lt;/var&gt;&lt;assign&gt;&lt;op&gt;=&lt;/op&gt;&lt;el&gt;<val type="int"&gt;1&lt;/var&gt;&lt;/el&gt;&lt;/assign&gt;|
|||
|`list` | **(**&lt;el&gt;`element`&lt;/el&gt;**, **&lt;el&gt;`element`&lt;/el&gt; ...**)** |Every element of list (i.e. between '**(**' and '**)**' is marked using **el** tag |  
|||
|function or method call `method`(`parameter`, `parameter`, ...) |&lt;call&gt;&lt;method domain="..." type="..."&gt;`method`&lt;/method&gt;(&lt;el&gt;`parameter`&lt;/el&gt;, &lt;el&gt;`parameter`&lt;/el&gt;,...) <br><br>**_Example:_**<br>&lt;call&gt;&lt;method&gt;strFmt&lt;/method&gt;(&lt;el&gt;&lt;val type="str"&gt;"%1 out of 10"&lt;/val&gt;&lt;/el&gt;,&lt;el&gt;&lt;var domain="basic" type="int"&gt;i&lt;/var&gt;&lt;/el&gt;&lt;/call&gt;| The **call** element contains **method** and one **el** for each parameter passed |
|||
|`statement`|&lt;st&gt;`statement`&lt;/st&gt;**;** <br><br>**_Example:_**<br>&lt;st&gt;&lt;kw&gt;if&lt;/kw&gt;(&lt;el&gt;&lt;var domain="basic" type="int"&gt;num&lt;/var&gt;&lt;op&gt;==&lt;/op&gt;<val|**st** tag wraps any X++ statement.| type="int"&gt;1&lt;/val&gt;&lt;/el&gt;&lt;/el&gt;)&lt;/st&gt;&lt;bl&gt;&lt;st&gt;&lt;kw&gt;break&lt;/kw&gt;;&lt;/st&gt;&lt;/bl&gt;
|||
|variable declaration `type variable`; |&lt;decl&gt;&lt;type domain="..."&gt;`type`&lt;/type&gt;&lt;var domain="..." type="`type`"&gt;`variable`&lt;/var&gt;&lt;/decl&gt; <br><br>**_Example:_**<br>&lt;decl&gt;&lt;var domain = "basic" type="int"&gt;num&lt;/var&gt;&lt;/decl&gt;|**decl** tag is used to mark declaration of the variable. The **type** and **var** tags are always present, optional **assign** may appear for initialization|
|||
|`type` `method`(`param decl`, ...)| &lt;def&gt;&lt;type domain="..."&gt;`type`&lt;/type&gt;&lt;method&gt;`method`&lt;/method&gt;(&lt;el&gt;`param decl`&lt;/el&gt;,&lt;el&gt;`param decl`&lt;/el&gt;, ...)&lt;/decl&gt; | **def** tag is used for method definition. Inside there will be **method** tag and each formal parameter will be wrapped with **el** and **decl**|
|||
|`embedded sql query`| &lt;sql&gt;`embedded sql query`&lt;/sql&gt; | **sql** tag wraps the embedded sql statements like **select**, **update_recordset**, **insert_recordset**|