This <a href="conditionals">conditional</a> tests the time taken for the last response.<br>

<H2>Attributes</H2>
<table>
<tr> <td><i>Name</i></td> <td><i>Format</i></td> <td><i>Description</i></td> </tr>
<tr> <td>greaterThan</td> <td>Boolean</td> <td>True tests for the response time greater than the one given, otherwise less than</td> </tr>
<tr> <td>timeInMs</td> <td>Long</td> <td>The response time in milli seconds to compare with</td> </tr>
<tr> <td>ifStatements</td> <td>Array</td> <td>The <a href="statements">statements</a> to run if the condition is true</td> </tr>
<tr> <td>elseStatements</td> <td>Array</td> <td>The <a href="statements">statements</a> to run if the condition is false</td> </tr>
<tr> <td>index</td> <td>Integer</td> <td>The index of the statement in the script</td> </tr>
<tr> <td>elementType</td> <td>String</td> <td>Always ZestConditionResponseTime</td> </tr>
</table>

<H2>JSON</H2>
An basic example:
<pre>
{
  "greaterThan": true,
  "timeInMs": 1000,
  "ifStatements": [],
  "elseStatements": [],
  "index": 2,
  "elementType": "ZestConditionResponseTime"
}
</pre>
<H2>See also</H2>
<ul>
<li><a href="core">Zest Core</a></td><td> for details about Zest</li>
</ul>
