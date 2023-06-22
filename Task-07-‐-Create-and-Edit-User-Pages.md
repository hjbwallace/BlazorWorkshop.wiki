Create separate pages that allow admins to create new users, and modify existing users.

[[images/task07-users.png]]
[[images/task07-createuser.png]]
[[images/task07-edituser.png]]

## Requirements
- Admin can enter all details for a user (except ID)
- Name and Email are required for a user
- Request should be validated so that the required fields are entered
  - If the request is not valid, an error should be shown for the admin to resolve
- When a user is successfully created or updated, the admin should be taken to the Users page
- Admin should be able to navigate to the Create page from the Users page
- Admin should be able to navigate to the Edit page from the Users page



<details>
<summary><h2>Solution</h2></summary>

### Users Page
- Add a new button to the Users page that navigates to the Create page via either a `href` tag or by using the `NavigationManager`
- Add a new button to each user on the Users page that points to the update route (something like `/users/1` for ID=1)

### Users Form
- Create a new component for the user form
- Create the form to be similar to the previous store form. In this case, the model will be a `User`
- For the store selection, we need to get a list of all stores from the Store Repository and then present them all as checkboxes to the user
  - In the example, the `UiModel` class adds the `IsSelected` property
  - This could also be achieved with a separate list
- Add parameters to the form to supply the User model and the submit action

### Create User Page
- Create a new page for creating a user
- Add the `UserForm` to the page and populate it with a new `User` instance
- The submit method should use `CreateAsync` on the User Repository

### Edit User Page
- Create a new page for updating a user that takes a `UserId` route parameter
Create a new page for the edit form 
- Add the `UserForm` to the page and populate it with an instance of `User` from the repo
- The submit method should use `UpdateAsync` on the User Repository

</details>
