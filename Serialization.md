# Note on serialization

Some time ago, we have decided to get rid of the reference to `Newtonsoft.Json` package.
The intentions were good, we thought that the `SimpleJson` library would be a good replacement that can be embedded to the library itself,
so we don't need to have any external references.

However, as many good intentions, that change created more issues than it solved. The number of issues on GitHub that are
related to JSON (de)serialization is growing and `SimpleJson` is long abandoned. We faced a choice to start maintaining
`SimpleJson` ourselves or use something else.

Since as per today almost every .NET project has a direct or indirect reference to `Newtonsoft.Json`, we decided to bring it back as a dependency
and get rid of `SimpleJson`. This will be done in RestSharp v107, the next major version.

To prepare for this change, we made quite a few changes in how serialization works in RestSharp. Before, objects were serialized
when added to the `RestRequest` by using one of the `AddBody` methods. That made it impossible to assign a custom
serializer on the client level, so it should have been done for each request. In v106.6 body parameter is serialized just
before executing the request. Delaying the serialization allowed us to add the client-level serializer.

It is still possible to assign custom (de)serializer per request, as before. In addition to that, you can
use the new method `IRestClient.UseSerializer(IRestSerializer restSerializer)`. The `IRestSerializer` interface
has methods for serialization and deserialization. Default serializers are the same as before.

From v106.6.2 you can use `Newtonsoft.Json` for the `RestClient` by using code from this [snippet](https://gist.github.com/alexeyzimarev/c00b79c11c8cce6f6208454f7933ad24).

In addition to that, you can change the default XML serialization to use the `System.Xml` serializer, also known
as `DotNetXmlSerializer` and `DotNetXmlDeserializer`. In v106.6.2, you can simply write:

```csharp
client.UseDotNetXmlSerializer();
```

# Serialization and deserialization

RestSharp includes deserializers to process XML and JSON. Upon receiving a response, RestClient chooses the correct deserializer to use based on the `Content-Type` returned by the server. The defaults can be overridden by adding a new handler using `AddHandler`, adding a different serializer (see above) or overriding the content type before deserialization is called using `OnBeforeDeserialization`. The built-in content types supported are:

* application/json - JsonDeserializer
* application/xml - XmlDeserializer
* text/json - JsonDeserializer
* text/xml - XmlDeserializer
* *+json - JsonDeserializer (content types using a Structured Suffix Syntax specifying JSON)
* *+xml - XmlDeserializer (content types using a Structured Suffix Syntax specifying XML)
* @*@ - XmlDeserializer (all other content types not specified)

The default deserializers attempt to remove the pain of having to parse XML or JSON. This is done by mapping to plain-ol' CLR objects. Your classes define how you want the returned data to be deserialized. Instead of traversing the data and searching for a matching property in your class, RestSharp uses your class as the starting point, looping through each publicly-accessible, writable property and searching for a corresponding element in the data returned.

*NOTE: DataAnnotation/DataMember are NOT supported by the default RestSharp Deserializers. In order to use those, you must implement and register your own IDeserializer that wraps a deserialization library compatible with those attributes.*

For example, this XML and JSON...

```xml
<Person>
    <Name>John</Name>
    <Id>28</Id>
</Person>
```
```json
{
    "Name": "John",
    "Id": 28
}
```

...would map to the same Person class:

```csharp
public class Person {
    public string Name { get; set; }
    public int Id { get; set; }
}
```

### Supported Property Types

#### XmlDeserializer

* Primitives (int, short, long, etc)
* Decimal 
* DateTime
* String
* Guid
* List&lt;T&gt;
* Nested classes
* Nullable versions of the above listed types

#### JsonDeserializer

* Primitives
* Decimal 
* DateTime
* String
* Guid
* List<T>
* Dictionary<T1, T2>
* Nested classes
* Nullable versions of the above listed types

### Name matching

#### XmlDeserializer

When searching data for a matching element, the default XML deserializer will look for elements and attributes in the following order:

* Element with exact name match
* Element with name matching lower-cased property name
* Element with name matching camel-cased property name
    * (Special case, see below)
* Element with underscores and dashes removed from name
* Attribute with exact name match
* Attribute with name matching lower-cased property name
* Attribute with name matching camel-cased property name
* Attribute with underscores and dashes removed from name

It is possible to use the @DeserializeAs@ attribute to change the name that will be searched in the property. This is useful if you want to name the property differently than its name in the XML.

Example usage:

```csharp
[DeserializeAs(Name = "forecast_information")]
public ForecastInformation Forecast { get; set; }
```

There is one special case where the value of an element will be returned. Only an example can explain it.

If the XML returned is like this:

```xml
<Response>Hello world</Response>
```

There's no way to directly represent that in a C# class:

```csharp
public class Response {
}
```

You need something to hold the value of the Response element. In this case, add a property called Value and it will be populated:

```csharp
public class Response {
     public string Value { get; set; }
}
```

This condition is checked for between searching for matching element names and matching attribute names.

#### JsonDeserializer

When searching data for a matching element, the default JSON deserializer will look for elements in the following order:

* Exact name match
* Camel-cased version of property name
* Lower-cased version of property name
* Property name with underscores added (e.g. ProductId -> Product_Id)
* Lower-cased version of "underscored" name (e.g. Product_id -> product_id)

As for the XML deserializer, it is possible to change how a property is mapped to the JSON key by setting a **DeserializeAs** attribute for the property.

Example usage

```csharp
[DeserializeAs(Name = "forecast_information")]
public ForecastInformation Forecast { get; set; }
```

### List/Dictionary Handling

#### XmlDeserializer

Two different types of lists are handled: parentless (inline) and regular (nested). For instance, *both* of the following XML structures...

```xml
<?xml version="1.0" encoding="utf-8" ?>
<InlineListSample>
    <image src="1.gif">value1</image>
    <image src="2.gif">value2</image>
    <image src="3.gif">value3</image>
    <image src="4.gif">value4</image>
</InlineListSample>

<?xml version="1.0" encoding="utf-8" ?>
<NestedListSample>
   <images>
      <image src="1.gif">value1</image>
      <image src="2.gif">value2</image>
      <image src="3.gif">value3</image>
      <image src="4.gif">value4</image>
    </images>
</NestedListSample>
```

...will map to the following C# schema:

```csharp
public class ListSample
{
    public List<Image> Images { get; set; }
}
    
public class Image
{
    public string Src { get; set; }
    public string Value { get; set; }
}
```

If by chance both element structures existed in the same document at the relevant point in the hierarchy, parented/nested/regular lists take priority.

#### JsonDeserializer

RestSharp supports both List<T> and Dictionary<string, T> when mapping to JSON arrays and dictionaries.

### Date Handling

#### XmlDeserializer

* If RestRequest.DateFormat is specified the value is retrieved using DateTime.ParseExact using your specified format string.

* If RestRequest.DateFormat is not specified, DateTime.Parse is used to evaluate the element value. If are dealing with a format that is not parsable with that method, change your property type to String and evaluate/process as need after retrieval.

#### JsonDeserializer

If your request does not specify a date format via RestRequest.DateFormat RestSharp attempts to deserialize your DateTime property values using the following format strings (in this order, with InvariantCulture);

* "u"
* "s" 
* "yyyy'-'MM'-'dd'T'HH':'mm':'ss'Z'"
* "yyyy-MM-ddTHH:mm:ssZ"
* "yyyy-MM-dd HH:mm:ssZ" 
* "yyyy-MM-ddTHH:mm:ss" 
* "yyyy-MM-ddTHH:mm:sszzzzzz"

The JsonSerializer supports the following JSON date styles by default. These are ignored if you specify RestRequest.DateFormat.

* ISO - **1910-09-25T09:30:25Z**
* Javascript Date Objects - **new Date(-1870352975000)**
* Unix Timestamps - **1435206458**

For JS date objects, the milliseconds are extracted and added to the Javascript epoch time and then adjusted for the time zone if specified.

### Customizing

#### Overriding the default deserializers

You can write your own deserializers to handle content. The steps are as follows:

* Create a class and implement IDeserializer
* Register a handler and associated content type using RestClient.AddHandler(contentType, IDeserializer). If the content type is already registered, it will be overridden by your specified handler. You can remove all registered handlers by calling RestClient.ClearHandlers() or just one by calling RestClient.RemoveHandler(contentType).

#### Overriding the default serializers

When making requests with XML or JSON request bodies, you can specify your own implementation of ISerializer to use.

```csharp
var request = new RestRequest();
request.RequestFormat = DataFormat.Xml;
request.XmlSerializer = new SuperXmlSerializer(); // implements ISerializer
request.AddBody(person); // object serialized to XML using your custom serializer;
```

#### Overriding `JsonSerializationStrategy`

When trying to support different casing strategies in C# and JSON (e. g. PascalCase in C# code and snake_case in JSON) you will run in trouble while serializing. Overriding `MapClrMemberNameToJsonFieldName` might help:

```csharp
class SnakeJsonSerializerStrategy : PocoJsonSerializerStrategy
{
    protected override string MapClrMemberNameToJsonFieldName(string clrPropertyName)
    {
        //PascalCase to snake_case
        return string.Concat(clrPropertyName.Select((x, i) => char.IsUpper(x) ? ( i > 0 ? "_" : "") + char.ToLower(x).ToString() : x.ToString()));
    }
}
```

Then in code:

```csharp
SimpleJson.CurrentJsonSerializerStrategy = new SnakeJsonSerializerStrategy();
```

[[&lt;&lt; Cross Platform Support|Cross Platform Support]] | [[Future Features Under Consideration &gt;&gt;|Future Features Under Consideration]]