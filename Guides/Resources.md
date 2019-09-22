# Resources

Here's an example of an Invoice resource:

```CSharp
public class Invoice : AbstractResource
{
    public string InvoiceNumber { get; set; }
}
```

This class is not fully functional though, since it does not have any type of storage attached to it.

To add storage to a resource, you should use the `StorageAttribute`. To add a simple Memory storage to our Invoice resource you simply add the attribute like this:

```CSharp
[Storage(typeof(MemoryStorage<Invoice>))]
public class Invoice : AbstractResource
{
    public string InvoiceNumber { get; set; }
}
```

Now, when you run your web app, you'll see a swagger page with all the CRUD endpoints for our Invoice resource.

## The ReadOnly attribute

Sometimes you might want to have a property which can be read, but not modified through the API, for example the date a resource was created.
To achieve this, you can use the `ReadOnlyAttribute` from `System.ComponentModel`.
When you use the `ReadOnlyAttribute` you must also define a default value for when a resource is created.
Below is an example of adding created-date to our Invoice resource.

```CSharp
[Storage(typeof(MemoryStorage<Invoice>))]
public class Invoice : AbstractResource
{
    public string InvoiceNumber { get; set; }

    [ReadOnly(true)]
    public DateTime CreatedDate { get; set; } = DateTime.UtcNow();
}
```
