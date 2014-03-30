> Note - Nelibur's based on WCF and you certainly have all the power of the **WCF**

## Step 0: Install Nelibur
* [Install Nelibur via NuGet](https://www.nuget.org/packages/Nelibur/)

## Step 1: Create WCF service

It's as simple as possible

```csharp
    [ServiceBehavior(InstanceContextMode = InstanceContextMode.PerCall)]
    public sealed class SampleSoapService : ISoapService
    {
        public void Process(Message message)
        {
            SoapServiceProcessor.Process(message);
        }

        public Message ProcessWithResponse(Message message)
        {
            return SoapServiceProcessor.ProcessWithResponse(message);
        }
    }
```
> **Note:** You can use all from WCF

## Step 2: Configure WCF service
```xml
<!--WCF-->
<system.serviceModel>
    <services>
        <service name="SimpleSoapService.SampleSoapService">
            <endpoint address="http://localhost:5060/service" binding="basicHttpBinding"
                        bindingConfiguration="ServiceBinding"
                        contract="Nelibur.ServiceModel.Contracts.ISoapService" />
        </service>
    </services>
    <bindings>
        <basicHttpBinding>
            <binding name="ServiceBinding">
                <security mode="None">
                    <transport clientCredentialType="None" />
                </security>
            </binding>
        </basicHttpBinding>
    </bindings>
</system.serviceModel>
```
> **Note:** Take a look on the service contract `Nelibur.ServiceModel.Contracts.ISoapService`. It's the 'ServiceContract'. The `ISoapService` uses [`Message`](http://msdn.microsoft.com/en-us/library/ms734675.aspx). It's an abstraction of Request and Response in WCF 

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
        _clients = _clients.Where(x => x.Id != request.Id).ToList();
    }

    public object GetWithResponse(GetClientRequest request)
    {
        Client client = _clients.Single(x => x.Id == request.Id);
        return new ClientResponse { Id = client.Id, Email = client.Email };
    }

    public object PostWithResponse(CreateClientRequest request)
    {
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
        Client client = _clients.Single(x => x.Id == request.Id);
        client.Email = request.Email;
        return new ClientResponse { Id = client.Id, Email = client.Email };
    }
}
```

## Final Step: Bind DTO to appropriate  RequestProcessor

In our example we've Post, Get, Delete and Put operations, so here's Bind
```csharp
SoapServiceProcessor.Configure(x =>
{
    x.Bind<CreateClientRequest, ClientProcessor>();
    x.Bind<UpdateClientRequest, ClientProcessor>();
    x.Bind<DeleteClientRequest, ClientProcessor>();
    x.Bind<GetClientRequest, ClientProcessor>();
});
```
This mean, when the `SampleSoapService` receive `CreateClientRequest`, then appropriate method in the `ClientProcessor` will be called

**Mission completed**


