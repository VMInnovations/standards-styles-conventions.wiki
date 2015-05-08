#Services Overview
Different pieces of business logic that operate on similar parts of the system are grouped together into services. Each service should encapsulate specific functionality and be flexible enough to be used independently as well as in conjunction with other services. The size of each service is subjective - some will small, others will be large.

##Endpoints
Services are added as routes to the RoutesCollection (Global.asax) of a web-application project. The **ServiceRoute** class is used to provide extension-less routes for WCF services. An instance of the **WebServicesHostFactory** is added to the ServiceRoute. The factory instantiates a new instance of the containing Service on a per-request basis.

The following is an example of how Services are registered in the system:

```
routes.Add(new ServiceRoute("Desired/Service/Path/DesiredServiceName", 
    new WebServiceHostFactory(), typeof(new.service.Type)));
```

##Project Organization
Services are grouped together logically in folders. The folder structure mimics the organization of pages in the system, but it is not a requirement. The following diagram is a sample of the folder structure of the services project: 
```
├── ServiceWebApplicationProject/
│   ├── LargeSystemArea/
│   │   ├── MoreFocusedSystemArea/
│   │   │   ├── IService.cs
│   │   │   ├── ServiceImpl.svc.cs
|   |   ├── RequestResponse.cs
```

##Service Organization
Each service is built following a loose set of guidelines to increase code readability and allow for system wide reporting statistics. Each service is made up of an interface and an implementation of the interface. 
####Service Interface
The following is sample interface:
```
using <whatever libraries need to be used />

namespace area.sample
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
The **ServiceContract** attribute defines a class as a WCF service contract. The **OperationContract** attribute indicates that a method is a part of a WCF service. The **WebInvoke** attribute indicates that an operation can be invoked through the WCF REST programming model.

##Service Implementation
Service implementations implement a prescribed interface. The following is a sample service implementation:
```
using <whatever libraries need to be used/>

namespace area.sample
{
    [ServiceParameterTracer]
    [AspNetCompatibilityRequirements(RequirementsMode = AspNetCompatibilityRequirementsMode.Allowed)]
    public class SampleService: ISampleService
    {
        public GetSampleDataResponse GetSampleData(GetSampleDataRequest request)
        {
            var response = new GetSampleDataResponse();
            response.TransactionID = request.RequestTransactionID;

            try
            {
                var innerUtility = DIFactory.Resolve<com.area.Utility>();
                response.Primitive = innerUtility.GetSampleData(request.Primitive, request.Object);
                response.Object = innerUtility.GetMoreSampleData(request.Primitive, request.Object);
            }
            catch (Exception e)
            {
                response.AddErrorMessage(e, true);
            }

            return response;
        }        
    }
}
```
The **ServiceParameterTracer** is a custom library used to collect statistics on service usage and performance. The **AspNetCompatabilityRequirements** attribute indicates if a WCF service can be run in compatibility mode. All operations are wrapped in a try/catch block, and when exceptions are caught they are added the the response object and gracefully returned to the client. The business logic of services is abstracted into smaller libraries that are invoked with Dependency Injection. Typically, these smaller libraries are passed primitive values, but that is not always the case. Smaller libraries can return both primitive and "object" types.

##Request/Response
ParameterTypes and ReturnTypes follow a Request/Response pattern. The **RequestResponse.cs** file hold all datacontracts used by the services in each system area. Classes in this files inherit either the **RequestMessageBase** class or the **ResponseMessageBase** class. These classes provide system-wide function used to collect service statistics, handle errors, track service execution.

#Dependency Injection
Services consume smaller libraries through the dependency injection pattern, which abstracts library instance instantiation away from the service. **Ninject** is used for dependency injection. Typically, smaller libraries use the constructor injection pattern, but can use other forms of dependency injection if the need should arise. 

The following is a sample library that will be injected into a service:
```
using <whatever liraries are used/>

namespace com.area.Utility
{
    public interface ISampleLibrary
    {
        int GetSampleValue(int requestValue);
    }

    public SampleLibrary : ISampleLibrary
    {
        private IOtherLibrary = _otherLibrary;
        public SampleLibrary(IOtherLIbrary otherLibrary)
        {
            this._otherLibrary = otherLibrary;
        }
        
        int GetSampleValue(int requestValue)
        {
             return (int)Math.Random();
             //return otherLibrary.GetValue(requestValue);
        }
    }
}
```

The **DIFactory** static class is used to inject a library onto a service. Libraries are grouped into **modules,** then loaded into a **kernel** that is used throughout the entire Services project. The following is an example of binding a service implementation to an interface in DIFactory:
```
_kernel.Bind<com.area.Utility.ISampleLibrary>().To<com.area.Utility.SampleLibrary>();
```
This binding instructs the _kernel (which can be considered DIFactory) to return an instance of the **SampleLibrary** class whenever it is asked to resolve the **ISampleLibrary** type.

#Core Projects
Business logic is abstracted to core projects then injected into services. This pattern allows for a high amount of re-usability, clearly separates concerns between services and business logic, and is very testable. 

Core projects following the following naming structure:
```
m3.Core.<LargeSystemArea>
```
Each large system area is a C# Class library project in the solution. Business logic classes within each project are named for their performed function and follow the same structure described in the Dependency Injection section.

#Libraries

* [Ninject](http://www.ninject.org/) - Library used for Dependency Injection.