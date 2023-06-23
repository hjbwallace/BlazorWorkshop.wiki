You can navigate to different pages in a couple of different ways
- Use a `href` tag 
- Use the `NavigationManager`

### `href` tag

- Same as good ol' MVC navigation
- Uses a relative path
- Great for simple navigation when the path is known
```
<a href="/stores/123">Go to store 123</a>
```

### NavigationManager

- Built in service for more complex navigation scenarios
- Useful when you want to navigate under certain conditions (if a process was successful) or if you want to go to different routes depending on some method outcome

```
@inject NavigationManager NavigationManager

<button @onclick="@(() => NavigationManager.NavigateTo("/home"))">Go Home</button>
```

### Force Navigation

Fun fact: navigation in Blazor doesn't technically take you to a new page. All it does is rewrite the URL and update all the page content. If you need to do a forced navigation (ie a proper page refresh) which is sometimes required when authentication is in play, do this:
```
NavigationManager.NavigateTo("/route", true);
```
