The form that is used when creating and editing a store is very similar. This is a great opportunity to refactor and use a shared component on both pages.

The differences between the two pages are:
- How the store model is populated
	- Create store uses a new instance
	- Edit store gets an instance from the database
- What happens when the form is submitted with a valid model
	- Create store calls the `CreateAsync` method
	- Edit store calls the `UpdateAsync` method

## Task

- Create a generic `StoreForm` component that can be used on both the Edit and Create pages
- Update the Create and Edit pages to use the new component

<details>
<summary><h2>Solution</h2></summary>

### Form Component
- Create a new component for the store form
- Copy the edit form from either the create or the edit page
- Add parameters to the form to supply the store model and the submit action

```
StoreForm.razor

<EditForm Model="@Store" OnValidSubmit="OnValidSubmit">
    <DataAnnotationsValidator />
    <ValidationSummary />

    ... (STORE FIELDS) ...

    <div>
        <button type="submit" class="btn btn-success">Save</button>
    </div>

</EditForm>

@code {
    [Parameter, EditorRequired]
    public Store Store { get; set; } = null!;

    [Parameter, EditorRequired]
    public EventCallback<Store> OnSubmit { get; set; }

    private async Task OnValidSubmit()
    {
        await OnSubmit.InvokeAsync(Store);
    }
}
```

### Create/Edit Pages
- Replace the `EditForm` with a call to the new component
- Supply the new component with the store that was previously used
- Supply the new component with the required save method

```
// CreateStore.razor
@page stores/create

@page "/stores/create"

<StoreForm Store=store OnSubmit="CreateStoreAsync" />

@code {
    private Store store = new() { IsEnabled = true };

    private async Task CreateStoreAsync(Store store)
    {
        await StoreRepository.CreateAsync(store);
        NavigationManager.NavigateTo("/stores");
    }
}
```

```
// EditStore.razor
@page "/stores/{StoreId:int}"

// Removing 'isLoading' logic for example
<StoreForm Store="store" OnSubmit="UpdateStoreAsync" />

@code {
    private Store? store;

    [Parameter]
    public int StoreId { get; set; }

    protected override async Task OnInitializedAsync()
    {
        store = await StoreRepository.GetAsync(StoreId);
    }

    private async Task UpdateStoreAsync(Store store)
    {
        await StoreRepository.UpdateAsync(store);
        NavigationManager.NavigateTo("/stores");
    }
}
```

</details>




