# Basic Usage
If you only have a small number of one-off requests to make to an API, you can use RestSharp like so:

```csharp
using RestSharp;
using RestSharp.Authenticators;

var client = new RestClient("https://api.twitter.com/1.1", DataFormat.Json);
client.Authenticator = new HttpBasicAuthenticator("username", "password");

var request = new RestRequest("statuses/home_timeline.json");

var response = client.Get(request);
```

`IRestResponse` contains all of the information returned from the remote server. You have access to the headers, content, HTTP status and more. 

It is recommended that you use the generic overloads like `Get<T>` to automatically deserialize the response into .NET classes. See [Recommended Usage](Recommended-Usage) for an example.

## Note about error handling

If there is a network transport error (network is down, failed DNS lookup, etc), `RestResponse.ResponseStatus` will be set to `ResponseStatus.Error`, otherwise it will be `ResponseStatus.Completed`. If an API returns a 404, `ResponseStatus` will still be `Completed`. If you need access to the HTTP status code returned you will find it at `RestResponse.StatusCode`. The `Status` property is an indicator of completion independent of the API error handling.
