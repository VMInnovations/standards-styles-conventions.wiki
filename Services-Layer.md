##Services Overview
Different pieces of business logic that operate on similar parts of the system are grouped together into services. Each service should encapsulate specific functionality and be flexible enough to be used independently as well as in conjunction with other services. The size of each service is subjective - some will small, others will be large.

###Endpoints
Services are added as routes to the RoutesCollection (Global.asax) of a web-application project. The **ServiceRoute** class is used to provide extension-less routes for WCF services. An instance of the **WebServicesHostFactory** is added to the ServiceRoute. The factory instantiates a new instance of the containing Service on a per-request basis.

The following is an example of how Services are registered in the system:

```
routes.Add(new ServiceRoute("Desired/Service/Path/DesiredServiceName", 
    new WebServiceHostFactory(), typeof(new.service.Type)));
```

###Project Organization
Services are grouped together logically in folders. The folder structure mimics the organization of pages in the system, but it is not a requirement. The following diagram is a sample of the folder structure of the services project: 
```
├── ServiceWebApplicationProject/
│   ├── LargeSystemArea/
│   │   ├── MoreFocusedSystemArea/
│   │   │   ├── IService.cs
│   │   │   ├── ServiceImpl.svc.cs
```

###Service Organization
Each service is built following a loose set of guidelines to increase code readability and allow for system wide reporting statistics. Each service is made up of an interface and an implementation of the interface. The following is sample interface:
```
using <whatever libraries need to be used />

namespace com.area.Sample
{
    [ServiceContract]
    public interface ISampleService
    {
        [OperationContract]
        [WebInvoke(BodyStyle = WebMessageBodyStyle.Wrapped, 
            Method = "POST", ResponseFormat = WebMessageFormat.Json)]
         GetSampleDataResponse GetSampleData(GetSampleDataRequest request);
    }
}

```
