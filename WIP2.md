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

|X++|Section|Content|
|--|--|--|
|`keyword`|XppML |&lt;kw&gt;`keyword`&lt;/kw&gt;| 
||Note|**kw** tag encloses all keywords|
||Example|&lt;kw&gt;break&lt;/kw&gt;|
||||
|{`...`}|XppML|**{** &lt;bl&gt;`...`&lt;/bl&gt;  **}** <br><br>|
||Note|**bl** tag encloses statements inside the curly brackets|
||Example|&lt;bl&gt;&lt;st&gt;&lt;kw&gt;break&lt;/kw&gt;;&lt;/st&gt;&lt;/bl&gt;|
||||
|`literal`|XppML|&lt;val type = "..."&gt;`literal`&lt;/val&gt;|
||Note|**val** tag is used to mark all types of literals- numbers, strings, dates, null, etc|
||Example|&lt;val type = "int"&gt;1&lt;/val&gt;|
||||
|`variable`|XppML|&lt;var domain = "..." type = "..."&gt;`variable`&lt;/var&gt;|
||Note|**var** tag denotes the reference to the variable|
||Example|&lt;var domain = "basic" type = "int"&gt;num&lt;/var&gt;|
||||
|`operator`|XppML|&lt;op&gt;`operator`&lt;/op&gt;|
||Note|**op** tag wraps every X++ operator|
||Example|&lt;op&gt;+=&lt;/op&gt; |
||||
|`variable` = `expression`|XppML|&lt;var domain = "..." type = "..."&gt;`variable`&lt;/var&gt;&lt;assign&gt;&lt;op&gt;`operator`&lt;/op&gt;&lt;el&gt;`expression`&lt;/el&gt;&lt;/assign&gt; |
||Note|**assign** tag is put just after the **var** to denote the assignment. It also has **op** for operation and **el** for expression.|
||Example|&lt;var domain = "basic" type ="int"&gt;n&lt;/var&gt;&lt;assign&gt;&lt;op&gt;=&lt;/op&gt;&lt;el&gt;<val type="int"&gt;1&lt;/var&gt;&lt;/el&gt;&lt;/assign&gt;|
||||
|`list`|XppML|**(**&lt;el&gt;`element`&lt;/el&gt;**, **&lt;el&gt;`element`&lt;/el&gt; ...**)**|
||Note|Every element of list (i.e. between '**(**' and '**)**' is marked using **el** tag|
||Example||
||||
|function or method call `method`(`parameter`, `parameter`, ...) |XppML|&lt;call&gt;&lt;method domain = "..." type = "..."&gt;`method`&lt;/method&gt;(&lt;el&gt;`parameter`&lt;/el&gt;, &lt;el&gt;`parameter`&lt;/el&gt;,...) |
||Note|The **call** element contains **method** and one **el** for each parameter passed|
||Example|&lt;call&gt;&lt;method&gt;strFmt&lt;/method&gt;(&lt;el&gt;&lt;val type="str"&gt;"%1 out of 10"&lt;/val&gt;&lt;/el&gt;,&lt;el&gt;&lt;var domain="basic" type="int"&gt;i&lt;/var&gt;&lt;/el&gt;&lt;/call&gt;|
||||
|`statement`|XppML|&lt;st&gt;`statement`&lt;/st&gt;**;**| type="int"&gt;1&lt;/val&gt;&lt;/el&gt;&lt;/el&gt;)&lt;/st&gt;&lt;bl&gt;&lt;st&gt;&lt;kw&gt;break&lt;/kw&gt;;&lt;/st&gt;&lt;/bl&gt;
||Note|**st** tag wraps any X++ statement.|
||Example|&lt;st&gt;&lt;kw&gt;if&lt;/kw&gt;(&lt;el&gt;&lt;var domain="basic" type="int"&gt;num&lt;/var&gt;&lt;op&gt;==&lt;/op&gt;<val|
||||
|variable declaration `type variable`; |XppML|&lt;decl&gt;&lt;type domain = "..."&gt;`type`&lt;/type&gt;&lt;var domain = "..." type = "`type`"&gt;`variable`&lt;/var&gt;&lt;/decl&gt;|
||||
||Note|**decl** tag is used to mark declaration of the variable. The **type** and **var** tags are always present, optional **assign** may appear for initialization|
||Example|&lt;decl&gt;&lt;var domain = "basic" type = "int"&gt;num&lt;/var&gt;&lt;/decl&gt;|
|`type` `method`(`param decl`, ...)|XppML|&lt;def&gt;&lt;type domain = "..."&gt;`type`&lt;/type&gt;&lt;method&gt;`method`&lt;/method&gt;(&lt;el&gt;`param decl`&lt;/el&gt;,&lt;el&gt;`param decl`&lt;/el&gt;, ...)&lt;/decl&gt;|
||Note|**def** tag is used for method definition. Inside there will be **method** tag and each formal parameter will be wrapped with **el** and **decl**|
||Example||
||||
|`embedded sql query`|XppML|&lt;sql&gt;`embedded sql query`&lt;/sql&gt;|
||Note|**sql** tag wraps the embedded sql statements like **select**, **update_recordset**, **insert_recordset**|
||Example||