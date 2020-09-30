The solution has two projects:
* MusalaSoftRestServiceTest
The first is an API to manage the gateways and peripherals belonging to it. Created with VisualStudio and ASP.NetCore.
You need to have NetCoreApp 3.1 and restore the associated nuget packages. As well as VisualStudio 2019 Version 16.7.4 or higher
* MusalaSoftRestServiceXUnitTest
The second is an xUnit project to test that the number of peripherals associated with a gateway is equal to or less than 10. As well as to check the get method of the GatewaysController.

This also contains a json file with the template to mount Postman and test some features of the API.