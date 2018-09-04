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

|**X++**|**Section**|**Content**|
|--|--|--|
|`keyword`|_Description_|**kw** tag encloses all keywords|
||_XppML_|&lt;kw&gt;`keyword`&lt;/kw&gt;|
||_Example_|&lt;kw&gt;break&lt;/kw&gt;|
||||
|{`...`}|_XppML_|**{** &lt;bl&gt;`...`&lt;/bl&gt;  **}** <br><br>|
||_Note_|**bl** tag encloses statements inside the curly brackets|
||_Example_|&lt;bl&gt;&lt;st&gt;&lt;kw&gt;break&lt;/kw&gt;;&lt;/st&gt;&lt;/bl&gt;|
||||
|`literal`|_XppML_|&lt;val type = "..."&gt;`literal`&lt;/val&gt;|
||_Note_|**val** tag is used to mark all types of literals- numbers, strings, dates, null, etc|
||_Example_|&lt;val type = "int"&gt;1&lt;/val&gt;|
||||
|`variable`|_XppML_|&lt;var domain = "..." type = "..."&gt;`variable`&lt;/var&gt;|
||_Note_|**var** tag denotes the reference to the variable|
||_Example_|&lt;var domain = "basic" type = "int"&gt;num&lt;/var&gt;|
||||
|`operator`|_XppML_|&lt;op&gt;`operator`&lt;/op&gt;|
||_Note_|**op** tag wraps every X++ operator|
||_Example_|&lt;op&gt;+=&lt;/op&gt; |
||||
|`variable` = `expression`|_XppML_|&lt;var domain = "..." type = "..."&gt;`variable`&lt;/var&gt;&lt;assign&gt;&lt;op&gt;`operator`&lt;/op&gt;&lt;el&gt;`expression`&lt;/el&gt;&lt;/assign&gt; |
||_Note_|**assign** tag is put just after the **var** to denote the assignment. It also has **op** for operation and **el** for expression.|
||_Example_|&lt;var domain = "basic" type ="int"&gt;n&lt;/var&gt;&lt;assign&gt;&lt;op&gt;=&lt;/op&gt;&lt;el&gt;<val type="int"&gt;1&lt;/var&gt;&lt;/el&gt;&lt;/assign&gt;|
||||
|`list`|_XppML_|**(**&lt;el&gt;`element`&lt;/el&gt;**, **&lt;el&gt;`element`&lt;/el&gt; ...**)**|
||_Note_|Every element of list (i.e. between '**(**' and '**)**' is marked using **el** tag|
||_Example_||
||||
|function or method call `method`(`parameter`, `parameter`, ...) |_XppML_|&lt;call&gt;&lt;method domain = "..." type = "..."&gt;`method`&lt;/method&gt;(&lt;el&gt;`parameter`&lt;/el&gt;, &lt;el&gt;`parameter`&lt;/el&gt;,...) |
||_Note_|The **call** element contains **method** and one **el** for each parameter passed|
||_Example_|&lt;call&gt;&lt;method&gt;strFmt&lt;/method&gt;(&lt;el&gt;&lt;val type="str"&gt;"%1 out of 10"&lt;/val&gt;&lt;/el&gt;,&lt;el&gt;&lt;var domain="basic" type="int"&gt;i&lt;/var&gt;&lt;/el&gt;&lt;/call&gt;|
||||
|`statement`|_XppML_|&lt;st&gt;`statement`&lt;/st&gt;**;**| type="int"&gt;1&lt;/val&gt;&lt;/el&gt;&lt;/el&gt;)&lt;/st&gt;&lt;bl&gt;&lt;st&gt;&lt;kw&gt;break&lt;/kw&gt;;&lt;/st&gt;&lt;/bl&gt;
||_Note_|**st** tag wraps any X++ statement.|
||_Example_|&lt;st&gt;&lt;kw&gt;if&lt;/kw&gt;(&lt;el&gt;&lt;var domain="basic" type="int"&gt;num&lt;/var&gt;&lt;op&gt;==&lt;/op&gt;<val|
||||
|variable declaration `type variable`; |_XppML_|&lt;decl&gt;&lt;type domain = "..."&gt;`type`&lt;/type&gt;&lt;var domain = "..." type = "`type`"&gt;`variable`&lt;/var&gt;&lt;/decl&gt;|
||||
||_Note_|**decl** tag is used to mark declaration of the variable. The **type** and **var** tags are always present, optional **assign** may appear for initialization|
||_Example_|&lt;decl&gt;&lt;var domain = "basic" type = "int"&gt;num&lt;/var&gt;&lt;/decl&gt;|
|`type` `method`(`param decl`, ...)|_XppML_|&lt;def&gt;&lt;type domain = "..."&gt;`type`&lt;/type&gt;&lt;method&gt;`method`&lt;/method&gt;(&lt;el&gt;`param decl`&lt;/el&gt;,&lt;el&gt;`param decl`&lt;/el&gt;, ...)&lt;/decl&gt;|
||_Note_|**def** tag is used for method definition. Inside there will be **method** tag and each formal parameter will be wrapped with **el** and **decl**|
||_Example_||
||||
|`embedded sql query`|_XppML_|&lt;sql&gt;`embedded sql query`&lt;/sql&gt;|
||_Note_|**sql** tag wraps the embedded sql statements like **select**, **update_recordset**, **insert_recordset**|
||_Example_||