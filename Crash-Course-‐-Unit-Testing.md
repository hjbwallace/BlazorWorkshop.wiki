[bUnit](https://bunit.dev/) is a great tool for writing unit tests against Blazor components. It allows you the render and interact with a component in memory and then assert based on the HTML that is generated.

To write a test using bUnit, all you have to do is have the test class inherit from `TestContext`. This will allow you to render components and test markup.

The `MarkupMatches` method that bUnit supplies is smart enough to ignore whitespace where appropriate. This means that you don't have to get the spacing of your assertion exactly right to have the test pass.

### Assert HTML

- Renders a component
- Asserts that the markup of the entire component is correct

```csharp
public class IndexPageTests : TestContext
{
    [Fact]
    public void IndexPageRendersCorrectly()
    {
        var component = RenderComponent<Pages.Index>();
        component.MarkupMatches(@"<h1>Store Admin</h1>
Welcome to the store admin site.");
    }
}
```

### Assert Specific HTML

- Renders a component
- Asserts that a specific part of the markup (in this case, the `<h1>`) is correct
- This is useful when there are large chunks of static markup on your component that you don't want in the assertion for every test case

```csharp
public class IndexPageTests : TestContext
{
    [Fact]
    public void IndexPageRendersCorrectly()
    {
        var component = RenderComponent<Pages.Index>();
        component.Find("h1").MarkupMatches(@"<h1>Store Admin</h1>");
    }
}
```