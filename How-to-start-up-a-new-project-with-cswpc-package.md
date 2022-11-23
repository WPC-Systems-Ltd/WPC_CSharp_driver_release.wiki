# 1. Create a new project in Visual Studio
 - After opened Visual Studio, choose `Create a new project`
<img src='https://user-images.githubusercontent.com/45706135/202611095-e3f432bc-75a6-4039-a180-26e9702a9e87.JPG' width="800px"/>

 - Then choose `Console App` and click `next step`
<img src='https://user-images.githubusercontent.com/45706135/202611572-da593cdd-9761-453a-9e93-9a182ef2178a.JPG' width="1000px"/>

 - Fill project name "WPC_Test" in box and click `next step`
<img src='https://user-images.githubusercontent.com/45706135/202611763-7ca634c1-fd5a-4b3b-acf9-93a6db5fd39c.JPG' width="800px"/>

 - Select `.NET6.0` in framework menu then click `create`
 <img src='https://user-images.githubusercontent.com/45706135/202611907-826b376c-d980-4837-bdd7-f4f5c4402b72.JPG' width="800px"/>
 
 - Now the project named "WPC_Test" is created and it also created a default .cs code named "Program.cs".
 <img src='https://user-images.githubusercontent.com/45706135/202612142-89a1cf08-24c0-4145-9966-65d5b22404ac.JPG' width="1000px"/>
 
# 2. Download and install `cswpc` through NuGet

> **Note**
> You have three different ways to install `cswpc`: (1)`PM` (2)`.NET CLI` or (3)`install Manually`. 

## a. Using `PM` (Package manager)

The [Package Manager](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-powershell) Console in Visual Studio uses PowerShell commands to interact with NuGet packages.

- Choose `Tools` -> `NuGet Package Manager` -> `Package Manager Console`  
 <img src='https://user-images.githubusercontent.com/45706135/202636440-115fa803-8f51-4d39-98b5-9b76918cdbcf.JPG' width="1000px"/> 

Use following commands: 
```
NuGet\Install-Package cswpc
```
 <img src='https://user-images.githubusercontent.com/45706135/202637413-405d8fbe-caaf-4d2e-a122-bf65fd0a8ce3.JPG' width="1000px"/>   

If installation complete successfully, the following message will be shown:

 <img src='https://user-images.githubusercontent.com/45706135/202638098-6b27d911-9c2d-492c-ad8e-f41e2503e988.JPG' width="1000px"/>    

## b. Using `.NET CLI` (.NET command-line interface)

The [.NET command-line interface (CLI)](https://learn.microsoft.com/en-us/dotnet/core/tools/) is a cross-platform toolchain for developing, building, running, and publishing .NET applications.

> **Note**
> Besides .NET CLI, You can use any other command prompt tool.

Change directory to your project folder path.
  
Use following commands:
```
dotnet add package cswpc
``` 
 <img src='https://user-images.githubusercontent.com/45706135/202640897-b2c8eb96-717b-418f-8d20-42bc1a935dab.JPG' width="1000px"/>  

If installation complete successfully, the following message will be shown:

 <img src='https://user-images.githubusercontent.com/45706135/202641823-1d13a132-134a-4aad-af77-bbf21d8d1124.JPG' width="1000px"/>  

## c. Install `cswpc` manually
 - Choose `Tools` -> `NuGet Package Manager` -> `Manage NuGet Packages for Solution...` 
 <img src='https://user-images.githubusercontent.com/45706135/202636291-e98e730b-4375-40dc-b732-cb2896bbb7a0.JPG' width="1000px"/> 
  
 - Go to `Browse` tab and search `cswpc`
 - Choose `WPC_Test` project and `install`

 <img src='https://user-images.githubusercontent.com/45706135/202614625-1e1ef793-986e-423b-8a8b-7c912165964d.JPG' width="1000px"/>
 
 - Click`OK`
 <img src='https://user-images.githubusercontent.com/45706135/202615044-6d53d6fe-d138-448b-8e12-005f7f10b6f5.JPG' width="600px"/> 
 
 - If installation complete successfully, the following message will be shown:
 <img src='https://user-images.githubusercontent.com/45706135/202615275-0a80ebaa-4dcd-499f-8785-1a6bf3dc1971.JPG' width="1000px"/>  
 
# 3. Use quick-start example code
 - Copy code below and paste it into `Program.cs` in your new project
```csharp
using WPC.Product;

// Get C# driver name
Console.WriteLine($"{Constant.PKG_NAME}");

// Get C# driver full name and version
Console.WriteLine($"{Constant.PKG_FULL_NAME} - Version {Constant.VERSION}");

// Get C# handle list  
foreach (var item in Constant.HANDLE_LIST) 
{
  Console.WriteLine($"{item}");  
} 
```  
 - Run it and you will get console ouput information like this
 <img src='https://user-images.githubusercontent.com/45706135/202616243-1171c977-847a-497a-864b-348769e6070a.JPG' width="1000px"/>  
 