# Open Visual Studio code
 - Choose `Create a new project`
<img src='https://user-images.githubusercontent.com/45706135/202611095-e3f432bc-75a6-4039-a180-26e9702a9e87.JPG' width="600px"/>

 - Choose `Console App` and click `next step`
<img src='https://user-images.githubusercontent.com/45706135/202611572-da593cdd-9761-453a-9e93-9a182ef2178a.JPG' width="600px"/>

 - Add project name `WPC_Test` and click `next step`
<img src='https://user-images.githubusercontent.com/45706135/202611763-7ca634c1-fd5a-4b3b-acf9-93a6db5fd39c.JPG' width="600px"/>

 - Select `.NET6.0` and and click `create`
 <img src='https://user-images.githubusercontent.com/45706135/202611907-826b376c-d980-4837-bdd7-f4f5c4402b72.JPG' width="600px"/>
 
 - `WPC_Test` is your project name and `Program.cs` is your default .cs file
 <img src='https://user-images.githubusercontent.com/45706135/202612142-89a1cf08-24c0-4145-9966-65d5b22404ac.JPG' width="600px"/>
 
# Download `cswpc` from NuGet

 - Choose `Tools` -> `NuGet Package Manager` -> `Manage NuGet Packages for Solution...` 
 <img src='https://user-images.githubusercontent.com/45706135/202614034-93f660b4-ea70-49cb-8245-1fb696ffd2b0.JPG' width="600px"/> 

 - Go to `Browse` tab and search `cswpc`
 - Choose `WPC_Test` project and `install`

 <img src='https://user-images.githubusercontent.com/45706135/202614625-1e1ef793-986e-423b-8a8b-7c912165964d.JPG' width="600px"/>
 
 - Click`OK`
 <img src='https://user-images.githubusercontent.com/45706135/202615044-6d53d6fe-d138-448b-8e12-005f7f10b6f5.JPG' width="600px"/> 
 
 - It will show information in the output
 <img src='https://user-images.githubusercontent.com/45706135/202615275-0a80ebaa-4dcd-499f-8785-1a6bf3dc1971.JPG' width="600px"/>  
 
# Use quick start example code
 - Paste code in `Program.cs`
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
 - Run it and you will get console ouput information
 <img src='https://user-images.githubusercontent.com/45706135/202616243-1171c977-847a-497a-864b-348769e6070a.JPG' width="600px"/>  
 