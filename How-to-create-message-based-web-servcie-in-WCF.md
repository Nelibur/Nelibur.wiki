> Note - Nelibur's based on WCF, so you've all power of **WCF**

## Step 0: Install Nelibur
* Manual download (Nuget package is coming soon)
* Add reference on Nelibur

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

## Step 3: Configure WCF service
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

Now you Implement any CRUD operation, on any your Data contract object and forget about `ServiceContract`