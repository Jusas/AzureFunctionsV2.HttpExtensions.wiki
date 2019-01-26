# IHttpResponseErrorFormatter

This interface implementation is expected to handle writing error responses. It is used from the default implementation of the [[IHttpExceptionHandler|IHttpExceptionHandler]].

The default implementation formulates customized responses for `ParameterFormatConversionException` and `ParameterRequiredException` and all for other exceptions produces a generic, 500 InternalServerError response.

To override the default handler you should register your implementation in the dependency injection provider, specifically to replace the default implementation. In practise you need to add the following line to your Function App startup code:

```C#
builder.Services.Replace(ServiceDescriptor.Singleton<IHttpResponseErrorFormatter, TImplementation>())
```

Example:

```C#
[assembly: WebJobsStartup(typeof(Startup), "MyStartup")]

namespace AzureFunctionsV2.HttpExtensions.Tests.FunctionApp.Startup
{
    public class Startup : IWebJobsStartup
    {
        public void Configure(IWebJobsBuilder builder)
        {
            builder.Services.Replace(
            ServiceDescriptor.Singleton<IHttpResponseErrorFormatter,
            MyOwnHttpResponseErrorFormatter>());            
        }
    }
}
```

## Troubleshooting

You may run into the issue that your startup code never runs, hence your custom implementation failing to register. This is a [somewhat known issue](https://github.com/Azure/Azure-Functions/issues/972) in Functions. Perhaps the simplest workaround ([described here](https://github.com/Azure/Azure-Functions/issues/972#issuecomment-439061767)) is to move the startup class to a separate assembly (ie. create a new class library and put it there) and then add it as a reference to your main Function App project.



