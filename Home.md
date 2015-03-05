## List of helper methods
<table>
    <tr>
        <th>Method</th>
        <th>HTTP status code</th>
        <th>Body</th>
        <th>Additional headers</th>
    </tr>

    <!-- Ok -->
    <tr>
        <td><code>JSendOk</code></td>
        <td>200</td>
        <td><pre>{"status" : "success", "data" : null}</pre></td>
        <td> -- </td>
    </tr>

    <!-- Ok -->
    <tr>
        <td><code>JSendOk(content)</code></td>
        <td>200</td>
        <td>
<pre>
{
    "status" : "success",
    "data" : { "Title" : "" }
}
</pre>
        </td>
        <td> -- </td>
    </tr>

    <!-- Created -->
    <tr>
        <td><code>JSendCreated(location, content)</code></td>
        <td>201</td>
        <td>
<pre>
{
    "status" : "success",
    "data" : { "Title" : "" }
}
</pre>
        </td>
        <td>Location</td>
    </tr>

    <!-- Created -->
    <tr>
        <td><code>JSendCreatedAtRoute(routeName, routeValues, content)</code></td>
        <td>201</td>
        <td>
<pre>
{
    "status" : "success",
    "data" : { "Title" : "" }
}
</pre>
        </td>
        <td>Location</td>
    </tr>

    <!-- Redirect -->
    <tr>
        <td><code>JSendRedirect(location)</code></td>
        <td>302</td>
        <td><pre>{"status" : "success", "data" : null}</pre></td>
        <td>Location</td>
    </tr>

    <!-- Redirect -->
    <tr>
        <td><code>JSendRedirectToRoute(location)</code></td>
        <td>302</td>
        <td><pre>{"status" : "success", "data" : null}</pre></td>
        <td>Location</td>
    </tr>

    <!-- Bad Request-->
    <tr>
        <td><code>JSendBadRequest(reason)</code></td>
        <td>400</td>
        <td><pre>{"status" : "fail", "data" : "reason"}</pre></td>
        <td> -- </td>
    </tr>

    <!-- Bad Request -->
    <tr>
        <td><code>JSendBadRequest(modelState)</code></td>
        <td>400</td>
        <td>
<pre>
{
    "status" : "fail",
    "data" : { "article.Title" : ["error1", "error2"] }
}
</pre>
        </td>
        <td> -- </td>
    </tr>

    <!-- Unauthorized -->
    <tr>
        <td><code>JSendUnauthorized(challenges)</code></td>
        <td>401</td>
        <td><pre>{"status" : "fail", "data" : "Authorization has been denied for this request."}</pre></td>
        <td>WWW-Authenticate</td>
    </tr>

    <!-- Not Found -->
    <tr>
        <td><code>JSendNotFound</code></td>
        <td>404</td>
        <td><pre>{"status" : "fail", "data" : "The requested resource could not be found."}</pre></td>
        <td> -- </td>
    </tr>

    <!-- Not Found -->
    <tr>
        <td><code>JSendNotFound(reason)</code></td>
        <td>404</td>
        <td><pre>{"status" : "fail", "data" : "reason"}</pre></td>
        <td> -- </td>
    </tr>

    <!-- Internal Server Error -->
    <tr>
        <td><code>JSendInternalServerError(message, errorCode, data)</code></td>
        <td>500</td>
        <td>
<pre>
{
    "status" : "error",
    "message" : "Error message",
    "code" : 123,
    "data" : { ... }
}
</pre>
        </td>
        <td> -- </td>
    </tr>

    <!-- Internal Server Error -->
    <tr>
        <td><code>JSendInternalServerError(exception, message, errorCode, data)</code></td>
        <td>500</td>
        <td>
<pre>
{
    "status" : "error",
    "message" : "Exception message",
    "code" : 123,
    "data" : "Exception stack trace"
}
</pre>
        </td>
        <td> -- </td>
    </tr>

</table>