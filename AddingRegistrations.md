Usually, you will want to register your components with the MicroDi container so that it knows how to instantiate your services when you resolve them.

## Using the registration helper
The recommended way to add registrations is via the registration helper, available via the container (or an object which implements `IReceivesRegistrations`).  This guides you through the process of registering each service.  This is performed like so, using methods upon the helper to build your registrations:

```csharp
container.AddRegistrations(helper => {
  // Use the helper to create each registration here
});
```

## Adding the registrations directly to the container
As an alternative, you may create your registrations yourself from instances which implement `IServiceRegistration`.  There is an overload on the `IReceivesRegistrations` interface which simply accepts a collection of such registrations as a paremeter, and will attempt to add them all to the container.

## Options common to all registrations
### Service type
The service type is mandatory for all registrations.  This corresponds to the `.As<T>()` method on the registration builder, or in some registration methods it is simply a method parameter.  The service type indicates the type which invokes this registration when a resolution is performed.

```csharp
// Some types
public interface IMyService
{ string GetName(); }
public class MyServiceImplementation : IMyService
{ public string GetName() => "Joe Bloggs"; }

// Registration code
container.AddRegistrations(helper => {
  helper.RegisterType<MyServiceImplementation>()
      .As<IMyService>();
});

// Resolution code
// myService would be an instance of MyServiceImplementation
var myService = container.Resolve<IMyService>();
```

When using the builder, _the service type must be chosen first_, before any of the other options.  If you wish to register a component using its own type as the service type, then use the `.AsOwnType()` method upon the builder.

### Registration name
This corresponds to the `.WithName(string name)` method on a registration builder (exposed via the registration helper).  By default registrations do not have a name but where they are named, it allows multiple registrations for the same [service type](AddingRegistrations#service-type) to coexist within the container.

The `Resolve` method includes overloads which take a `string name` parameter.  Where a name is provided, if it matches a named registration then the named registration is used in favour of an unnamed registration.

If a name is provided to the `Resolve` method and it does not match any named registrations, then:

1. The resolver will use an unnamed registration as a fallback
2. If there is no unnamed registration then:
    * The resolver will attempt to resolve an unregistered service, if the type to be resolved qualifies and [the corresponding option] is enabled
    * Or it will raise an exception indicating that the type is not registered

[the corresponding option]: MicroDiConfiguration#resolveunregisteredtypes

Default: **null** (an unnamed registration)

### Cacheable
This indicates whether or not instances created by this registration may be cached, corresponding to the `.Cacheable()` and `.NotCacheable()` methods on the builder.  Caching (in this context) means that subsequent resolutions using the same registration will return the same object instance and will not create a new object.  Set this to **false** if you wish a new object to be created every time for this registration.

Please note that this functionality is also controlled via [a caching option on the container itself]; if that is set to **false** then no caching will occur regardless of this per-registration setting.  Also, setting a registration as not-cacheable using the registration builder will also set [dispose with container](#dispose-with-container) to false.

[a caching option on the container itself]: MicroDiConfiguration#useinstancecache
[Instance registrations]: AddingRegistrations#instance-registrations

Default: **true**

Also note that this _cannot be set to false_ for **[Instance registrations]**.

### Dispose with container
After a container creates an object instance, assuming that [the cache is enabled] and that the registration is [cacheable](RegisteringServices#cacheable), then that instance is eligible for automatic disposal when the container which created it is disposed.

If this setting is **true** then the object instance will be disposed once its associated container is disposed; if **false** then it will not be disposed, even if it were eligible.  Note that a registration may not have this set to true, if their cacheable setting is false.  This setting corresponds to the `.DisposeWithContainer()` and `.DoNotDisposeWithContainer()` methods on the registration builder.

The default value for this setting is dependant upon the registration type.  In short, if the container does not create the instance then by default it will not automatically dispose it.
* [Type registrations](AddingRegistrations#type-registrations) default to **true**
* [Factory registrations](AddingRegistrations#factory-registrations) default to **true**
* [Instance registrations](AddingRegistrations#instance-registrations) default to **false**

[the cache is enabled]: MicroDiConfiguration#useinstancecache
    
## The registrations available
This section will concentrate on the first mechanism desctibed, using the **registration helper**.  The same options are of course available to every registration.

### Type registrations
A type registration registers a non-abstract class to be instantiated by the container when it is resolved.  When resolution occurs, the container will select the constructor on that type which has _the most parameters_. Whether or not it considers non-public constructors or not is controlled by [a setting on the container itself](MicroDiConfiguration#usenonpublicconstructors).  If more than one eligible constructors are tied for the most parameters then an exception will be raised; use a [factory registration](AddingRegistrations#factory-registrations) to choose the appropriate constructor.

### Factory registrations
A factory registration uses a **delegate** to resolve an instance of a type.  This may be a simple inline lambda function or a method.  Any parameters to that method will themselves be resolved.

You may use factory registrations in order to perform 'dynamic' resolution of components.  Consider the following example, which requires the [self-register a resolver](MicroDiConfiguration#selfregisteraresolver) container option to be enabled:

```csharp
// Registrations
container.AddRegistrations(helper => {
  helper.RegisterType<WorkingDayProvider>()
      .As<IGetsCurrentWorkingDay>();
  helper.RegisterType<WeekdayOrderingService>()
      .AsOwnType();
  helper.RegisterType<WeekendOrderingService>()
      .AsOwnType();
  helper.RegisterFactory(GetOrderingService)
      .AsOwnType()
      .NotCacheable();
});

// Factory method
IFulfilsOrders GetOrderingService(IResolvesServices resolver)
{
  var workingDayProvider = resolver.Resolve<IGetsCurrentWorkingDay>();
  var isWeekend = workingDayProvider.GetToday().IsWeekend;
  
  if(isWeekend) return resolver.Resolve<WeekendOrderingService>();
  return resolver.Resolve<WeekdayOrderingService>();
}
```

Via this example, any time the container is used to resolve an instance of `IFulfilsOrders`, it will provide an instance of either the weekend or weekday service, depending upon the current day.

### Instance registrations
An instance registration provides an existing object instance (created by whatever means appropriate) to the container. This object instance is returned as the result of resolution.