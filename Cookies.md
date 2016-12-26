## Automatic Cookie Management

RestSharp 102.4+ supports using a shared `System.Net.CookieContainer` for all requests from any `IRestClient` instance. By doing so, any cookies set or unset in responses will be used in subsequent requests. In order to use a shared `CookieContainer`, simply set the property on your `RestClient` instance before using it:

```csharp
var client = new RestClient("http://server/");
client.CookieContainer = new System.Net.CookieContainer();
```

## Manual Cookie Management

TODO

[<< ParameterTypes For RestRequest ](https://github.com/restsharp/RestSharp/wiki/ParameterTypes-for-RestRequest)
