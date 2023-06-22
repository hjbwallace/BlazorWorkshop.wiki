Create a page that allows admins to update existing stores.

[[images/task03-stores.png]]
[[images/task03-editstore.png]]

## Requirements
- Admin can enter all details for a store (except ID)
- Name, Email and Address are all required for a store
- Request should be validated so that the required fields are entered
  - If the request is not valid, an error should be shown for the admin to resolve
- When a store is successfully created, the admin should be taken to the Stores page
- Admin should be able to navigate to the Edit page from the Stores page

## Resources
- https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/routing?view=aspnetcore-7.0#route-parameters

<details>
<summary><h2>Solution</h2></summary>

- Add a new button to each store on the stores page that points to the update route (something like `/stores/1` for ID=1)
- Create a new page for the edit form that takes a `StoreId` route parameter
- Add an `EditForm` which contains each of the store properties - this should be almost identical to the previous Create Store form
- The `Model` property should be an instance of `Store` that was fetched from the repository based on the supplied ID
- The `OnValidSubmit` property should be a new method that saves the model to the repository and then performs the navigation via the `NavigationManager`

</details>

