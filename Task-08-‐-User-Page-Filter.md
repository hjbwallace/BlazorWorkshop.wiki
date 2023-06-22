Add a filter to the users page so that an admin can filter the users by name and/or store.

[[images/task08-users.png]]

## Requirements
- Admin can filter the users by name and/or store
- Search should allow partial store name matches
- A search with no text should return all users (unless a store is specified)
- Results should be ordered by name
- Store filter should default to "all stores"

<details>
<summary><h2>Solution</h2></summary>

- Can either use an `EditForm` or just a `<button>` that uses `@onclick` calls a filter method
  - The EditForm approach allows hitting "Enter" to search out of the box but can bite you if you have nested forms
- If you are filtering the users in-memory, you will have to keep track of which are shown to the user. A couple of options to achieve this:
	- Use a `IsVisible` flag on each store entities
	- Have a separate list of shown ids and check against this when populating the table

</details>

