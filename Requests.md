Requests are instructions to interact with web applications.<br>

<H2>Attributes</H2>
<table>
<tr> <td><i>Name</i></td> <td><i>Format</i></td> <td><i>Description</i></td> </tr>
<tr> <td>url</td> <td>String</td> <td>The URL to access</td> </tr>
<tr> <td>data</td> <td>String</td> <td>Data to supply, eg in a POST request</td> </tr>
<tr> <td>method</td> <td>String</td> <td>The HTTP method</td> </tr>
<tr> <td>headers</td> <td>String</td> <td>Any non standard headers required</td> </tr>
<tr> <td>response</td> <td>String</td> <td>An optional example of the <a href="responses">response</a> expected</td> </tr>
<tr> <td>transformations</td> <td>Array</td> <td>The <a href="transformations">transformations</a> to be applied to the request</td> </tr>
<tr> <td>assertions</td> <td>Array</td> <td>The <a href="assertions">assertions</a> performed on the response</td> </tr>
<tr> <td>index</td> <td>Integer</td> <td>The index of the statement in the script</td> </tr>
<tr> <td>elementType</td> <td>String</td> <td>Always ZestRequest</td> </tr>
</table>

<H2>JSON</H2>
An example basic request:
<pre>
{
  "url": "http://www.example.com/test?aaa=bbb&ccc=ddd",
  "data": "",
  "method": "GET",
  "headers": "",
  "response": {},
  "transformations": [],
  "assertions": [],
  "index": 1,
  "elementType": "ZestRequest"
}
</pre>
<H2>See also</H2>
<ul>
<li><a href="core">Zest Core</a></td><td> for details about Zest</li>
</ul>
