The `EditForm` component is what we use to add data entry to a Blazor component.

- An `EditForm` requires either [`EditContext`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.forms.editform.editcontext#microsoft-aspnetcore-components-forms-editform-editcontext)` or [`Model`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.forms.editform.model#microsoft-aspnetcore-components-forms-editform-model) to be defined. These are how changes are tracked and validation is performed.
- A list of the different built in components can be found [here](https://learn.microsoft.com/en-us/aspnet/core/blazor/forms-and-input-components?view=aspnetcore-7.0#built-in-input-components)

### Built-In Component Examples

```

// TextBox
<InputText id="name" @bind-Value="@model.Name" placeholder="Joe Bloggs" />

// CheckBox
<InputCheckbox type="checkbox" @bind-Value="@model.IsEnabled" />

// ComboBox
<InputSelect @bind-Value="model.Option" >
    <option value="1">Option 1</option>
    <option value="2">Option 2</option>
    <option value="3">Option 3</option>
</InputSelect>

```

### Simple Form


```
<EditForm Model="@exampleModel" OnSubmit="@ValidSubmit">
    <InputText @bind-Value="exampleModel.Name" />
    <button type="submit">Submit</button>
</EditForm>

@code {
    private ExampleModel exampleModel = new();

    private void Submit()
    {
        // Gets called regardless of model state
    }
}

public class TestModel
{
    [Required]
    public string? Name { get; set; }
}
```

### Simple Form With Validation


```
<EditForm Model="@exampleModel" OnValidSubmit="@ValidSubmit">
    <DataAnnotationsValidator /> // Shows any issues when the model is validated
    <ValidationSummary />

    <InputText @bind-Value="exampleModel.Name" />

    <button type="submit">Submit</button>
</EditForm>

@code {
    private ExampleModel exampleModel = new();

    private void ValidSubmit()
    {
        // Only gets called if the model passed the attribute validation
    }
}

public class TestModel
{
    [Required]
    public string? Name { get; set; }
}
```


## Resources
- [Forms and Input Components](https://learn.microsoft.com/en-us/aspnet/core/blazor/forms-and-input-components)

## Troubleshooting
- If a button click in your form (not the submit button) is causing the form to submit early - it's because `<button>` defaults with `type=submit`. If you change that to `type=button` you should be in the clear.