## [Parameters](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/?view=aspnetcore-7.0#component-parameters)

You can pass parameters to a component in two ways:
- Directly when calling a component
- As part of the route for pages

Parameters allow you to make reusable components that can be customised depending on their specific use case.

```razor
// GuidGenerator.razor

<p>@Message</p>
<button class="btn" @onclick="() => generatedGuid = Guid.NewGuid()">Generate GUID</button>
<p>@generatedGuid</p>

@code {
    private Guid? generatedGuid;

    [Parameter]
    public string? Message { get; set; }
}
```

```razor
// ExamplePage.razor

<GuidGenerator Message="Generate a GUID" />

```




## Using [Callbacks](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/event-handling?view=aspnetcore-7.0#eventcallback) in Components

Callbacks allow you to pass data back from a child component to the parent component when some action is completed. This is handy when you are using a generic component that has different logic depending on the page.

```razor
// GuidGenerator.razor

<p>@Message</p>
<button class="btn" @onclick="ClickCallback">Generate GUID</button>

@code {
    [Parameter]
    public string? Message { get; set; }

    [Parameter]
    public EventCallback<Guid> Callback { get; set; }

    private async Task ClickCallback() => Callback.InvokeAsync(Guid.NewGuid());
}
```

```razor
// ExamplePage.razor

<GuidGenerator Message="Generate a GUID" Callback="guid => generatedGuid" />

<p>Generated GUID: @generatedGuid</p>

@code {
    private Guid? generatedGuid;
}
```

## Resources
- [Component parameters | ASP.NET Core Razor components](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/?view=aspnetcore-7.0#component-parameters)