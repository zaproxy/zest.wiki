Responses are optionally included in Zest scripts to give an example of the data expected to be returned as a result of a <a href="requests">request</a>.<br>
They are not used by the Zest runtime but may be displayed or otherwise used by the tools that include Zest.<br>
The data included in responses does not have to be complete, so strings in the original response can be removed or redacted if required.

<H2>Attributes</H2>
<table>
<tr> <td><i>Name</i></td> <td><i>Format</i></td> <td><i>Description</i></td> </tr>
<tr> <td>headers</td> <td>String</td> <td>The headers returned</td> </tr>
<tr> <td>body</td> <td>String</td> <td>The body returned</td> </tr>
<tr> <td>statusCode</td> <td>String</td> <td>The HTTP status code expected</td> </tr>
<tr> <td>responseTimeInMs</td> <td>String</td> <td>The original response time in ms</td> </tr>
<tr> <td>elementType</td> <td>String</td> <td>Always ZestResponse</td> </tr>
</table>


<H2>JSON</H2>
An example basic response:
<pre>
{
  "headers": "HTTP/1.1 200 OK\r\nDate: Wed, 03 Apr 2013 10:41:18 GMT\r\nConnection: Keep-Alive\r\nContent-Type: text/html\r\n\r\n",
  "body": "",
  "statusCode": 200,
  "responseTimeInMs": 40,
  "elementType": "ZestResponse"
}
</pre>

<H2>See also</H2>
<ul>
<li><a href="core">Zest Core</a></td><td> for details about Zest</li>
</ul>
