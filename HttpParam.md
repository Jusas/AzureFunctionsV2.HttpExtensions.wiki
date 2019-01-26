# HttpParam&lt;T&gt;

The HttpParam&lt;T&gt; class is used as a value holder class for the HTTP parameters. Its purpose is purely to provide the infrastructure a way to access and edit the value of a HTTP parameter. It holds the request parameter value, the `HttpExtensionAttribute` that relates to it ([[HttpQueryAttribute|HttpQueryAttribute]], [[HttpBodyAttribute|HttpBodyAttribute]], [[HttpFormAttribute|HttpFormAttribute]], [[HttpHeaderAttribute|HttpHeaderAttribute]]) and the value of the parameter.

