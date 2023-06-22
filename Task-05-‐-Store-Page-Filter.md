Add a filter to the stores page so that an admin can filter the stores by name.

[[images/task05-stores.png]]

## Requirements
- User can filter the stores by name 
- Search should allow partial store name matches
- A search with no text should return all stores
- Results should be ordered by name

<details>
<summary><h2>Solution</h2></summary>

- Can either use an `EditForm` or just a `<button>` that uses `@onclick` calls a filter method
  - The EditForm approach allows hitting "Enter" to search out of the box but can bite you if you have nested forms
- If you are filtering the stores in-memory, you will have to keep track of which are shown to the user. A couple of options to achieve this:
	- Use a `IsVisible` flag on each store entities
	- Have a separate list of shown ids and check against this when populating the table

Example App achieves this using:
- [`UiModel`](https://github.com/hjbwallace/BlazorWorkshop/blob/main/src/StoreAdmin.ExampleApp/Shared/UiModel.cs) class which wraps the store model and adds an `IsVisible` property
- [`StoreFilterCriteria`](https://github.com/hjbwallace/BlazorWorkshop/blob/main/src/StoreAdmin.ExampleApp/Stores/StoreFilterCriteria.cs) model to apply the entered text to the list of stores
- Criteria is shown on the store page using an [`EditForm`](https://github.com/hjbwallace/BlazorWorkshop/blob/678aae1dd2ee80537a75a1ba0cee29ca2c435262/src/StoreAdmin.ExampleApp/Stores/Stores.razor#L13)

</details>

