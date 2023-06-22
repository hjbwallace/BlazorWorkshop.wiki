# Prerequisites

- Install the `ASP.NET and web development` workload in Visual Studio
- Install the `.NET 7` Runtime

# Getting the Code

To get started, clone the [BlazorWorkshop](https://github.com/hjbwallace/BlazorWorkshop) repository:

```
git clone https://github.com/hjbwallace/BlazorWorkshop.git
```

There are two solutions in this repository in the `/src/` directory:
- StoreAdmin - Example
- StoreAdmin - Workshop

## StoreAdmin - Workshop

This is the solution where you will be making your changes. 
The solution is comprised of two different projects:
- `StoreAdmin.Core`
- `StoreAdmin.WorkshopApp`

The `Core` project handles all the data access that you will need throughout the workshop. This has been done so that you can cut down time spent in database and server concerns and spend more time learning Blazor and the Razor syntax. You should not need to make any changes to this library.

The `WorkshopApp` project is a standard Blazor Server application with all the templated code that comes as part of creating a new Blazor project. The only changes to this project from the default is adding in logic to talk to the `Core` library and the [`CreateDatabaseAsync`](https://github.com/hjbwallace/BlazorWorkshop/blob/678aae1dd2ee80537a75a1ba0cee29ca2c435262/src/StoreAdmin.WorkshopApp/Program.cs#L45) method in `Program` to setup the database.


## StoreAdmin - Example

This is an example implementation of the final product in the workshop. Ideally you won't have to refer to this many times but it should help as a guide if you get stuck during the session.


# Running the App

- Open the `StoreAdmin - Workshop.sln` solution in Visual Studio
- Set `StoreAdmin.WorkshopApp` as the startup project
- Hit `F5` and hope for the best!

