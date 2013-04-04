This <a href="conditionals">conditional</a> tests the status code of the last response.<br>

<H2>Attributes</H2>
<table>
<tr> <td><i>Name</i></td> <td><i>Format</i></td> <td><i>Description</i></td> </tr>
<tr> <td>code</td> <td>Long</td> <td>The status code to compare with</td> </tr>
<tr> <td>ifStatements</td> <td>Array</td> <td>The <a href="statements">statements</a> to run if the status code matches</td> </tr>
<tr> <td>elseStatements</td> <td>Array</td> <td>The <a href="statements">statements</a> to run if the status code does not match</td> </tr>
<tr> <td>index</td> <td>Integer</td> <td>The index of the statement in the script</td> </tr>
<tr> <td>elementType</td> <td>String</td> <td>Always ZestConditionStatusCode</td> </tr>
</table>

<H2>JSON</H2>
An basic example:
<pre>
{
  "code": 200,
  "ifStatements": [],
  "elseStatements": [],
  "index": 2,
  "elementType": "ZestConditionStatusCode"
}
</pre>
<H2>See also</H2>
<ul>
<li><a href="core">Zest Core</a></td><td> for details about Zest</li>
</ul>
