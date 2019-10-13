# Resource event listeners

Sometimes you might want to perform certain action when a resource is created, updated or deleted.

The `ResourceEventListener<T>` class allows you to listen for any CUD operations performed on a resource `T`. The event listener has 4 virtual functions which you can override to listen to the corresponding events.

- `void OnCreate(T resource)`
- `void OnUpdate(T resource)`
- `void OnDelete(Guid Id)`

The `ResourceEventListener<T>` class has 2 constructors. One expects a `Storage<T>` object and is meant to be used with resources defined in the same service.
The other expects an `EventClient` and is meant to be used with resources defined in other services.
