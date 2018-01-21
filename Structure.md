I have structured the application in 6 projects:

* BAU.Api: Web API for other projects can consume data.
* BAU.Data: Data layer project, in this project I have used Entity FrameWork Code First and we can find all data contexts methods.
* BAU.Logic: Logic Layer, in this project I have implemented all logic required.
* BAU.LogicTest: Some unit tests for BAU.Logic methods.
* BAU.Models: I have create a separated project for include all the models inside.
* BAU.Web: ASP .NET MVC web application.

**Dependencies**

* BAU.Api: BAU.Logic.dll and BAU.Models.dll
* BAU.Data: BAU.Models.dll
* BAU.Logic: BAU.Models.dll and BAU.Data.dll
* BAU.LogicTest: BAU.Logic.dll and BAU.Models.dll
* BAU.Models: No dependencies
* BAU.Web: BAU.Logic.dll and BAU.Models.dll