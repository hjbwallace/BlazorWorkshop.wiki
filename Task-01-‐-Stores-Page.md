Create a page that allows users to see a list of the current stores.

[[images/task01-stores.png]]

## Requirements
- Show all store details in a table
- All stores are shown, regardless of if they are enabled
- Stores should be ordered by their name
- Page should be available in the navigation menu
- Admins should be told if the page is still loading

## Resources
- [ASP.NET Core Blazor dependency injection | Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/dependency-injection?view=aspnetcore-7.0#request-a-service-in-a-component)

<details>
<summary><h2>Solution</h2></summary>

- Take inspiration from the `FetchData.razor` page that comes in the Blazor template
- Inject a service for listing out the stores - make sure it is registered in the Service Provider!
- Make sure the `@page` attribute has been applied
- Add an extra entry to `NavMenu.razor` to access the page - you can just copy one of the existing entries and change the `href`

</details>

