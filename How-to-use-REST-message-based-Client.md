> Note - Nelibur's based on WCF and you certainly have all the power of the **WCF**

## Step 0: Install Nelibur
* [Install Nelibur via NuGet](https://www.nuget.org/packages/Nelibur/)

## Step 1: Create instance of JsonServiceClient
`JsonServiceClient` requires the same paramas as [HttpClient](http://msdn.microsoft.com/en-us/library/system.net.http.httpclient.aspx)

For example:

```csharp
var serviceAddress = "http://localhost:9092/webhost"
var client = new JsonServiceClient(serviceAddress);
```

## Final Step: Use it
```csharp

var serviceAddress = "http://localhost:9092/webhost"
var client = new JsonServiceClient(serviceAddress);

var createRequest = new CreateClientRequest
    {
        Email = "email@email.com"
    };
ClientResponse response = client.Post<CreateClientRequest, ClientResponse>(createRequest);

var updateRequest = new UpdateClientRequest
    {
        Email = "new@email.com",
        Id = response.Id
    };
response = client.Put<UpdateClientRequest, ClientResponse>(updateRequest);

var getClientRequest = new GetClientRequest
    {
        Id = response.Id
    };
response = client.Get<GetClientRequest, ClientResponse>(getClientRequest);

var deleteRequest = new DeleteClientRequest
    {
        Id = response.Id
    };
client.Delete(deleteRequest);
```
> **Note:** SoapServiceClient've appropriate **Async** operations: DeleteAsync, GetAsync, PostAsync, PutAsync