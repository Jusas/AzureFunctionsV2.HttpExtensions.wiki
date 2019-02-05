# Authentication and authorization

## Overview

AzureFunctionsV2.HttpExtensions provides an attribute based JWT authentication and 
authorization feature that can be enabled by configuring the authentication filter
and by applying the `HttpJwtAuthorizeAttribute` to the action method. 

The implementation
itself is rather simple: if a method has the `HttpJwtAuthorizeAttribute` applied and the
authentication/authorization has been configured properly with `TokenValidationParameters` in 
the `JwtAuthenticationOptions`, the `JwtHttpAuthorizationFilter` will check for an 
Authorization header with a Bearer token and will attempt to validate the token. If the 
validation fails an exception gets thrown (and the default exception filter will return 401).

If a custom authorization filter has been defined in the `JwtAuthenticationOptions` it will
be called after the token has been validated to perform further authorization checks.
If the token is valid and custom authorization code does not throw an exception, the user
is considered authorized.

## Configuring authentication and authorization

The function filter `JwtHttpAuthorizationFilter` is responsible for performing the
authorization and authentication. It's around and doing its thing by default so
all you need to do to start using it is to configure it properly.

To start using auth in your Function App, you'll need to configure the `JwtAuthenticationOptions` 
in your startup code.
The options have two properties:

```C#
public class JwtAuthenticationOptions
{
    public TokenValidationParameters TokenValidationParameters { get; set; }
    public Func<ClaimsPrincipal, SecurityToken, IList<HttpJwtAuthorizeAttribute>, Task> CustomAuthorizationFilter { get; set; }
}
```

The __TokenValidationParameters__ define how to validate the token. You can use the default
`TokenValidationParameters` class for this or alternatively use the provided 
`OpenIdConnectJwtValidationParameters` class in case you're using an OIDC endpoint
like in the case of using Auth0.

The __CustomAuthorizationFilter__ is (if provided) used to authorize the user after
the token has been validated. The resolved ClaimsPrincipal, SecurityToken and the list
of HttpJwtAuthorizeAttributes applied to the method are provided as parameters to
the custom validator.

### Example configurations

Configuration using an OIDC endpoint (Auth0):

```C#
[assembly: WebJobsStartup(typeof(Startup), "MyStartup")]

namespace MyFunctionApp
{
  public class Startup : IWebJobsStartup
  {
    public void Configure(IWebJobsBuilder builder)
    {
      // Configure authentication/authorization
      builder.Services.Configure<JwtAuthenticationOptions>(options =>
      {
        options.TokenValidationParameters = new OpenIdConnectJwtValidationParameters()
        {
          OpenIdConnectConfigurationUrl = "https://your-tenant.eu.auth0.com/.well-known/openid-configuration",
          ValidAudiences = new List<string>() { "XLjNBiBCx3_CZUAK3gagLSC_PPQjBDzX" },
          ValidateIssuerSigningKey = true,
          NameClaimType = ClaimTypes.NameIdentifier
        };
        // Optional authorization code.
        options.CustomAuthorizationFilter = async (principal, token, attributes) => 
        {
          // Perform authorization.
        };
      });
    }
  }
}
```

Configuration with a manually provided security key.

```C#
builder.Services.Configure<JwtAuthenticationOptions>(options =>
{
  string publicCert = @"my-base64-encoded-certificate";
  var x509cert = new X509Certificate2(Convert.FromBase64String(publicCert));
  SecurityKey sk = new X509SecurityKey(x509cert);
  sk.KeyId = x509cert.Thumbprint;
  options.TokenValidationParameters = new TokenValidationParameters()
  {
    ValidIssuers = new List<string>() { "https://my-issuer" },
    ValidAudiences = new List<string>() { "my-audience" },
    IssuerSigningKeys = new List<SecurityKey>() { sk },
    ValidateIssuerSigningKey = true,
    NameClaimType = ClaimTypes.NameIdentifier
  };
});
```

## Using authentication and authorization on Functions

### The HttpJwtAuthorizeAttribute

```C#
[HttpJwtAuthorize] // Require JWT authorization.
[FunctionName("MyFunction")]
public static async Task<IActionResult> MyFunction(...)
```

The authentication and authorization implementation relies on the use of the
`HttpJwtAuthorizeAttribute`. Methods that have the attribute (or any attribute inheriting
from it) are discovered when the authentication filter is first run and authentication
is then forced upon those methods.

As implied above, you may also create your own attribute that inherits from the
`HttpJwtAuthorizeAttribute` that provides more utility than the default attribute, and
then use the attribute properties in your custom authorization implementation, as
your implementation gets these attributes as a parameter.

### The HttpJwt attribute and HttpUser class

```C#
public static async Task<IActionResult> MyFunction(..., [HttpJwt]HttpUser user)
```

To gain access to the resolved ClaimsPrincipal inside your Function code, you
can add the a parameter of type `HttpUser` to your Function signature.
You must also apply the `HttpJwt` Binding attribute to it; this indicates that this
parameter is populated from the JSON Web Token and is also internally used
to identify the HttpUser parameter and is technically necessary in order to be able to have
the parameter present in the Function signature.

## Examples

### Example basic usage

```C#
[FunctionName("JwtAuthTest1")]
[HttpJwtAuthorize] // Require JWT authorization.
public static async Task<IActionResult> JwtAuthTest1(
    [HttpTrigger(AuthorizationLevel.Function, "get", Route = null)] HttpRequest req,
    [HttpJwt]HttpUser user, // ClaimsPrincipal will be populated with user data here.
    ILogger log)
{
  // user.ClaimsPrincipal contains the ClaimsPrincipal.
}
```

### Example advanced usage

```C#
// Define your own attribute.
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public class MyOwnAuthorizeAttribute : HttpJwtAuthorize
{
  public string RequiredRole { get; set; }
}

// The Function.
[FunctionName("JwtAuthTest1")]
[MyOwnAuthorize(RequiredRole = "admin")] // Require JWT authorization.
public static async Task<IActionResult> JwtAuthTest1(
    [HttpTrigger(AuthorizationLevel.Function, "get", Route = null)] HttpRequest req,
    [HttpJwt]HttpUser user, // ClaimsPrincipal will be populated with user data here.
    ILogger log)
{
}

// Custom authorization code inside startup.
builder.Services.Configure<JwtAuthenticationOptions>(options =>
{
    // ...
    // Optional authorization code.
    options.CustomAuthorizationFilter = async (principal, token, attributes) => 
    {
      MyOwnAuthorizeAttribute myAttr = attributes.FirstOrDefault(a => a.GetType() == typeof(MyOwnAuthorize));
      if(myAttr != null)
      {
        // Get role from UserRepository or user's ClaimsPrincipal or something and compare...
        if(userRole != myAttr.RequiredRole)
          throw new HttpUnauthorizedException("User does not have the required role!");
      }
    };
});
```

