##Services Overview
Different pieces of business logic that operate on similar parts of the system are grouped together into services. Each service should encapsulate specific functionality and be flexible enough to be used independently as well as in conjunction with other services. The size of each service is subjective - some will small, others will be large.

###Service Host Organization
Services are added as routes to the RoutesCollection (Global.asax) of a web-application project. The **ServiceRoute** class is used to provide extension-less routes for WCF services. An instance of the **WebServicesHostFactory** is added to the ServiceRoute. The factory instantiates a new instance of the containing Service on a per-request basis.

The following is an example of how Services are registered in the system:

```
routes.Add(new ServiceRoute("Desired/Service/Path/DesiredServiceName", 
new WebServiceHostFactory(), typeof(new.service.Type)));
```