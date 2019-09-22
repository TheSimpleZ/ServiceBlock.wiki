# ServiceBlock

This library gives you a declarative approach to defining REST APIs. It's based on ASP.NET, but gives your a resource oriented workflow.

The purpose of this library is not to provide customizability.
Rather, it's to reduce a lot of the noise that comes with setting up a micro-service, allowing the developer to focus on writing business logic.

- [ServiceBlock](#serviceblock)

  - [Guide](#guide)
    - [Authentication](#authentication)
    - [Resources](#resources)
      - [The ReadOnly attribute](#the-readonly-attribute)
    - [Resource event listeners](#resource-event-listeners)
    - [Health checks](#health-checks)
  - [Deploy API](#deploy-api)

### Resources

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

#### The ReadOnly attribute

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

### Resource event listeners

Sometimes you might want to perform certain action when a resource is created, read, updated or deleted. Or you might want to modify the resource before it's read/written to the storage.

The `ResourceEventListener<T>` class allows you to listen for any CRUD operations performed on a resource `T`. The event listener has 4 virtual functions which you can override to listen to the corresponding events.

- `Task<IEnumerable<T>> OnGet(IEnumerable<T> resources)`
- `Task<T> OnGet(T resource)`
- `Task<T> OnCreate(T resource)`
- `Task<T> OnReplace(T resource)`
- `Task OnDelete(Guid Id)`

All read operation events are fired **after** the resource is retrieved from storage. The return value will be returned to the caller.

All write operation events are fired **before** the resource is sent to storage. The return value will be the value that's stored.

### Health checks

A basic health check endpoint has been implemented at `/health`.

## Deploy API

The application is meant to be run as a docker container. To build the container, simply run:

```
dotnet build -c Release
docker build -t InvoiceService .
docker run --rm -it -p 8080:80 InvoiceService
```

Now open your web browser an navigate to `http://localhost:8080`.
