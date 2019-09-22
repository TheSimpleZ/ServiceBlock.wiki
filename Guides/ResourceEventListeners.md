# Resource event listeners

Sometimes you might want to perform certain action when a resource is created, read, updated or deleted. Or you might want to modify the resource before it's read/written to the storage.

The `ResourceEventListener<T>` class allows you to listen for any CRUD operations performed on a resource `T`. The event listener has 4 virtual functions which you can override to listen to the corresponding events.

- `Task<IEnumerable<T>> OnGet(IEnumerable<T> resources)`
- `Task<T> OnGet(T resource)`
- `Task<T> OnCreate(T resource)`
- `Task<T> OnReplace(T resource)`
- `Task OnDelete(Guid Id)`

All read operation events are fired **after** the resource is retrieved from storage. The return value will be returned to the caller.

All write operation events are fired **before** the resource is sent to storage. The return value will be the value that's stored.
