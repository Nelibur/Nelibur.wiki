> Note - Nelibur's based on WCF, so you've all power of **WCF**

## Step 0: Install Nelibur
* Manual download (Nuget package is coming soon)
* Add reference on Nelibur

## Step 1: Configure WCF service client
```xml
<!--WCF-->
<system.serviceModel>
    <client>
        <endpoint name="NeliburRestService" address="http://localhost:9092/webhost"
                    binding="webHttpBinding"
                    contract="Nelibur.ServiceModel.Contracts.IJsonService">
        </endpoint>
    </client>
</system.serviceModel>
```
> **Note:** Take a look on the service contract `Nelibur.ServiceModel.Contracts.IJsonService`. It's the 'ServiceContract'. 

## Step 2: Create instance of JsonServiceClient
`SoapServiceClient` requires only one parameter - WCF client endpoint name

`var client = new JsonServiceClient("NeliburRestService");`

## Final Step: Use it
```csharp
var client = new JsonServiceClient("NeliburRestService");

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