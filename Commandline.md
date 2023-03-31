The Zest Java Reference library can run scripts from the command line.

After [building](https://github.com/zaproxy/zest#building) unpack the standalone command line application (e.g. `zest-0.16.0.zip`) and `cd` into the extracted directory.

The options supported are reported when you run the Zest shell script:
<pre>
./bin/zest
Usage: -script &lt;file&gt;[-summary | -list] [-prefix &lt;http://prefix&gt;] [-token &lt;name&gt;=\&lt;value&gt;]...
    [-http-auth-site &lt;site&gt; -http-auth-realm &lt;realm&gt; -http-auth-user &lt;user&gt; -http-auth-password &lt;password&gt;]
    For more information about Zest visit https://github.com/zaproxy/zest/
</pre>

<H2>Parameters</H2>
<table>
<tr> <td><i>Name</i></td> <td><i>Description</i></td> </tr>
<tr> <td>-script</td> <td>Allows you to specify the Zest script to use</td> </tr>
<tr> <td>-summary</td> <td>Displays a summary of the Zest script without running it</td> </tr>
<tr> <td>-list</td> <td>Lists the Zest script without running it</td> </tr>
<tr> <td>-prefix</td> <td>Replaces the prefix with the one specified when the script is run</td> </tr>
<tr> <td>-token</td> <td>Sets the specified token values when the script is run</td> </tr>
<tr> <td>-http-auth-site</td> <td>Replaces the HTTP authentication site with the one specified when the script is run</td> </tr>
<tr> <td>-http-auth-realm</td> <td>Replaces the HTTP authentication realm with the one specified when the script is run</td> </tr>
<tr> <td>-http-auth-user</td> <td>Replaces the HTTP authentication user with the one specified when the script is run</td> </tr>
<tr> <td>-http-auth-password</td> <td>Replaces the HTTP authentication password with the one specified when the script is run</td> </tr>
</table>
<p>
If a script is supplied and neither -summary or -list are specified then the script will be run.
<H2>See also</H2>
<ul>
<li><a href="examples">Example</a> for more examples</li>
<li><a href="home">Home</a> for an overview of Zest</li>
</ul>
