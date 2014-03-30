> Note - Nelibur's based on WCF and you certainly have all the power of the **WCF**

## Step 0: Install Nelibur
* [Install Nelibur via NuGet](https://www.nuget.org/packages/Nelibur/)

## Step 1: Create WCF service

It's as simple as possible

```csharp
[ServiceBehavior(InstanceContextMode = InstanceContextMode.PerCall)]
public sealed class SampleWebService : IJsonService
{
    public void Delete(Message message)
    {
        RestServiceProcessor.Process(message);
    }

    public Message DeleteWithResponse(Message message)
    {
        return RestServiceProcessor.ProcessWithResponse(message);
    }

    public void Get(Message message)
    {
        RestServiceProcessor.Process(message);
    }

    public Message GetWithResponse(Message message)
    {
        return RestServiceProcessor.ProcessWithResponse(message);
    }

    public void Post(Message message)
    {
        RestServiceProcessor.Process(message);
    }

    public Message PostWithResponse(Message message)
    {
        return RestServiceProcessor.ProcessWithResponse(message);
    }

    public void Put(Message message)
    {
        RestServiceProcessor.Process(message);
    }

    public Message PutWithResponse(Message message)
    {
        return RestServiceProcessor.ProcessWithResponse(message);
    }
}
```
> **Note:** You can use all from WCF

## Step 2: Configure WCF service
```xml
<!--WCF-->
<system.serviceModel>
    <services>
        <service name="SimpleRestService.SampleWebService">
            <host>
                <baseAddresses>
                    <add baseAddress="http://localhost:9092/webhost" />
                </baseAddresses>
            </host>
            <endpoint binding="webHttpBinding"
                        contract="Nelibur.ServiceModel.Contracts.IJsonService" />
        </service>
    </services>
</system.serviceModel>
```
> **Note:** Take a look on the service contract `Nelibur.ServiceModel.Contracts.IJsonService`. It's the 'ServiceContract'. The `IJsonService` uses [`Message`](http://msdn.microsoft.com/en-us/library/ms734675.aspx). It's an abstraction of Request and Response in WCF 

## Step 3: Create message processor

Now you can implement any [CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operation, on any your [Data Transfer Object](http://martinfowler.com/eaaCatalog/dataTransferObject.html) and forget about `ServiceContract`

For example: `ClientProcessor` implements Post, Get, Delete and Put operations above a Client

```csharp
public sealed class ClientProcessor : IPostWithResponse<CreateClientRequest>,
                                    IGetWithResponse<GetClientRequest>,
                                    IDelete<DeleteClientRequest>,
                                    IPutWithResponse<UpdateClientRequest>
{
    private static List<Client> _clients = new List<Client>();

    public void Delete(DeleteClientRequest request)
    {
        Console.WriteLine("Delete Request: {0}\n", request);
        _clients = _clients.Where(x => x.Id != request.Id).ToList();
    }

    public object GetWithResponse(GetClientRequest request)
    {
        Console.WriteLine("GetWithResponse Request: {0}", request);
        Client client = _clients.Single(x => x.Id == request.Id);
        return new ClientResponse { Id = client.Id, Email = client.Email };
    }

    public object PostWithResponse(CreateClientRequest request)
    {
        Console.WriteLine("PostWithResponse Request: {0}", request);
        var client = new Client
            {
                Id = Guid.NewGuid(),
                Email = request.Email
            };
        _clients.Add(client);
        return new ClientResponse { Id = client.Id, Email = client.Email };
    }

    public object PutWithResponse(UpdateClientRequest request)
    {
        Console.WriteLine("PutWithResponse Request: {0}", request);
        Client client = _clients.Single(x => x.Id == request.Id);
        client.Email = request.Email;
        return new ClientResponse { Id = client.Id, Email = client.Email };
    }
}
```
The example the same as for SOAP message based service client, because all code based on the CRUD paradigm

## Final Step: Bind DTO to appropriate  RequestProcessor

In our example we've Post, Get, Delete and Put operations, so here's Bind
```csharp
RestServiceProcessor.Configure(x =>
{
    x.Bind<CreateClientRequest, ClientProcessor>();
    x.Bind<UpdateClientRequest, ClientProcessor>();
    x.Bind<DeleteClientRequest, ClientProcessor>();
    x.Bind<GetClientRequest, ClientProcessor>();
});
```
This mean, when the `SampleWebService` receive `CreateClientRequest`, then appropriate method in the `ClientProcessor` will be called

**Mission completed**


