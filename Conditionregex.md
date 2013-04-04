This <a href="conditional.html">conditional</a> tests whether the specified regex is present.<br>

<H2>Attributes</H2>
<table>
<tr> <td><i>Name</i></td> <td><i>Format</i></td> <td><i>Description</i></td> </tr>
<tr> <td>regex</td> <td>String</td> <td>The regular expression to test for</td> </tr>
<tr> <td>location</td> <td>String</td> <td>The location to test, either HEAD or BODY</td> </tr>
<tr> <td>ifStatements</td> <td>Array</td> <td>The <a href="statements">statements</a> to run if the regex is found</td> </tr>
<tr> <td>elseStatements</td> <td>Array</td> <td>The <a href="statements">statements</a> to run if the regex is not found</td> </tr>
<tr> <td>index</td> <td>Integer</td> <td>The index of the statement in the script</td> </tr>
<tr> <td>elementType</td> <td>String</td> <td>Always ZestConditionRegex</td> </tr>
</table>

<H2>JSON</H2>
An basic example:
<pre>
{
  "regex": "alert\(1\);",
  "location": "BODY",
  "ifStatements": [],
  "elseStatements": [],
  "index": 2,
  "elementType": "ZestConditionRegex"
}
</pre>
<H2>See also</H2>
<ul>
<li><a href="core">Zest Core</a></td><td> for details about Zest</li>
</ul>
