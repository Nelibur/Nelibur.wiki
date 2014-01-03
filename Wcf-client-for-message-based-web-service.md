> Note - Nelibur's based on WCF, so you've all power of **WCF**

## Step 0: Install Nelibur
* Manual download (Nuget package is coming soon)
* Add reference on Nelibur

## Step 2: Configure WCF service client
```xml
<!--WCF-->
<system.serviceModel>
    <client>
        <endpoint address="http://localhost:5060/service"
                    binding="basicHttpBinding"
                    contract="Nelibur.ServiceModel.Contracts.ISoapService" name="NeliburSoapService" />
    </client>
</system.serviceModel>
```
> **Note:** Take a look on the service contract `Nelibur.ServiceModel.Contracts.ISoapService`. It's the 'ServiceContract'. 
