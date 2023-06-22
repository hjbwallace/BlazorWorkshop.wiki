Create a page that allows admins to create a new store.

[[images/task02-createstore.png]]

## Requirements
- Admin can enter all details for a store (except ID)
- Name, Email and Address are all required for a store
- Request should be validated so that the required fields are entered
  - If the request is not valid, an error should be shown for the admin to resolve
- When a store is successfully created, the admin should be taken to the Stores page
- Admin should be able to navigate to the Create page from the Stores page

## Resources
- [Routing and navigation | Navigation Manager](https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/routing?view=aspnetcore-7.0#uri-and-navigation-state-helpers)

<details>
<summary><h2>Solution</h2></summary>

- Add a new button to the Stores page that navigates to the Create page via either a `href` tag or by using the `NavigationManager`
- Create a new page for the create form
- Add an EditForm which contains each of the store properties
- The Model property should be a new instance of Store which already has the required fields ready to validate
- The `OnValidSubmit` property should be a new method that saves the model to the repository and then performs the navigation via the `NavigationManager`
  - Using `OnValidSubmit` means that it will only be hit if the model (Store in this case) passes all validation

</details>

