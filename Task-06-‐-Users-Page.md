Create a page that allows admins to see a list of the current store users.

[[images/task06-users.png]]

## Requirements
- Show all user details in a table
- All users are shown, regardless of if they are enabled
- Users should be ordered by their name
- Users should show the amount of stores they have access to (rather than the store names)
- Page should be available in the navigation menu
- Admins should be told if the page is still loading

<details>
<summary><h2>Solution</h2></summary>

- Take inspiration from the new Stores page that was built previously
- Inject a service for listing out the users - make sure it is registered in the Service Provider!
- Make sure the `@page` attribute has been applied
- Add an extra entry to `NavMenu.razor` to access the page - you can just copy one of the existing entries and change the `href`

</details>

