## Working with .NET
***
The vZDC technology stack uses the C# and .NET platform

Download the latest version of .NET [here](https://dotnet.microsoft.com/en-us/download)

The recommended IDE is Visual Studio 2022 which can be found [here](https://visualstudio.microsoft.com/)

You can also use VSCode and the .NET CLI, but research that on your own time.

Please look up documentation on using C# and .NET, as well as Visual Studio on your own time.

### Project Breakdown

* ZDC.Client - The client project, utilizes Blazor WASM.
* ZDC.Server - The backend project, utilizes ASP.NET.
* ZDC.Shared - A shared library containing database models, dtos, exceptions, and more.
* ZDC.Jobs - A console project to run many of the jobs such as roster update, weather update, controller logs, and more.

Ensure you look at existing code and use the same standards if you are submitting a pull request.