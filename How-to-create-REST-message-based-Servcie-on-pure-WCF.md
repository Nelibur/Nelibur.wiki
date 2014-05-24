> Note - Nelibur's based on WCF and you certainly have all the power of the **WCF**

## Step 0: Install Nelibur
* [Install Nelibur via NuGet](https://www.nuget.org/packages/Nelibur/)

## Step 1: Create WCF service

It's as simple as possible

```csharp
[ServiceBehavior(InstanceContextMode = InstanceContextMode.PerCall)]
public sealed class SampleWebService : IJsonService
{
    public Message Delete(Message message)
    {
        return NeliburRestService.Process(message);
    }

    public void DeleteOneWay(Message message)
    {
        NeliburRestService.ProcessOneWay(message);
    }

    public Message Get(Message message)
    {
        return NeliburRestService.Process(message);
    }

    public void GetOneWay(Message message)
    {
        NeliburRestService.ProcessOneWay(message);
    }

    public Message Post(Message message)
    {
        return NeliburRestService.Process(message);
    }

    public void PostOneWay(Message message)
    {
        NeliburRestService.ProcessOneWay(message);
    }

    public Message Put(Message message)
    {
        return NeliburRestService.Process(message);
    }

    public void PutOneWay(Message message)
    {
        NeliburRestService.ProcessOneWay(message);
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
public sealed class ClientProcessor : IPost<CreateClientRequest>,
                                    IGet<GetClientRequest>,
                                    IDeleteOneWay<DeleteClientRequest>,
                                    IPut<UpdateClientRequest>
{
    private static List<Client> _clients = new List<Client>();

    public void DeleteOneWay(DeleteClientRequest request)
    {
        Console.WriteLine("Delete Request: {0}\n", request);
        _clients = _clients.Where(x => x.Id != request.Id).ToList();
    }

    public object Get(GetClientRequest request)
    {
        Console.WriteLine("GetWithResponse Request: {0}", request);
        Client client = _clients.Single(x => x.Id == request.Id);
        return new ClientResponse { Id = client.Id, Email = client.Email };
    }

    public object Post(CreateClientRequest request)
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

    public object Put(UpdateClientRequest request)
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
NeliburRestService.Configure(x =>
{
    x.Bind<CreateClientRequest, ClientProcessor>();
    x.Bind<UpdateClientRequest, ClientProcessor>();
    x.Bind<DeleteClientRequest, ClientProcessor>();
    x.Bind<GetClientRequest, ClientProcessor>();
});
```
This mean, when the `SampleWebService` receive `CreateClientRequest`, then appropriate method in the `ClientProcessor` will be called

**Mission completed**


