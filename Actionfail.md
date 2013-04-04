The Fail action is used to indicate that the script has not been successful.<br>
It is typically a child of a <a href="conditionals">conditional</a> statement and used to indicate that a vulnerability has been triggered.

<H2>Attributes</H2>
<table>
<tr> <td><i>Name</i></td> <td><i>Format</i></td> <td><i>Description</i></td> </tr>
<tr> <td>message</td> <td>String</td> <td>The failure message to display to the user</td> </tr>
<tr> <td>index</td> <td>Integer</td> <td>The index of the statement in the script</td> </tr>
<tr> <td>elementType</td> <td>String</td> <td>Always ZestActionFail</td> </tr>
</table>


<H2>JSON</H2>
An example basic response:
<pre>
{
  "message": "There is an XSS vulnerability in the 'search' parameter",
  "index": 1,
  "elementType": "ZestActionFail"
}
</pre>

<H2>See also</H2>
<ul>
<li><a href="core">Zest Core</a></td><td> for details about Zest</li>
</ul>
