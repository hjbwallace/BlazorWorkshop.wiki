

To define a page, just add the `@page` tag to the top of a `.razor` file. Pages can be saved anywhere in the project - they do not need to be in a `Pages` folder.

- Pages can have multiple routes available at the same time, as long as they don't conflict with another page.

```
// Multiple @page in single file
@page "/contracts/new"
@page "/contracts"
```

- Parameters can be passed to a page via url
  - An optional parameter is defined with a `?` (eg. `@page "/contracts/search/{query?}"`)

```
// Contracts.razor
@page "/contracts/{Id:int}" 

@code {
    [Parameter]
    public int Id { get; set; }
}
```

- A page is still just a component that can be added to another page if required
  - The above example could be added to another page as:

```
<Contracts Id=123 />
```