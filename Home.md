MicroDi is a small and extensible [dependency injection container], also sometimes referred to as an inversion of control container. It aims to serve [a niche between 'large' DI containers and no DI at all].

[dependency injection container]: https://en.wikipedia.org/wiki/Dependency_injection
[a niche between 'large' DI containers and no DI at all]: WhoMightUseMicroDi

## Getting a MicroDi container
The first step in making use of MicroDi is to get an `IContainer` instance.  From here you may register the services you wish to include in dependency injection and begin resolving services.

The recommended way to do this is to use a container builder - available via the static method `Container.CreateBuilder()`.  At this point you may use this builder to [set MicroDi's configuration options].  These options influence how the container will function and may enable/disable a number of items of functionality.  Once the options are configured you may call `.Create()` to get the container itself.

[set MicroDi's configuration options]: MicroDiConfiguration

## Adding registrations
The next thing you will typically want to do with your container is to add registrations for the services you wish to resolve.  Note that it is possible to resolve classes from a container without first registering them, if [the corresponding option] is enabled. In summary, registrations are added using the following method; more information is found on [the registrations wiki page].

```csharp
container.AddRegistrations(helper => {
  // Use the helper to create each registration here
});
```

[the corresponding option]: MicroDiConfiguration#resolveunregisteredtypes
[the registrations wiki page]: AddingRegistrations

## Based on BoDi
MicroDi began its life as a fork of another lightweight DI container, named [BoDi]. BoDi was originally created for the [SpecFlow] project.

It is possible, via a ['compatibility' NuGet package], to use MicroDi as [a drop-in replacement for BoDi]. 

[BoDi]: https://github.com/gasparnagy/BoDi
[SpecFlow]: http://specflow.org/
['compatibility' NuGet package]: https://www.nuget.org/packages/CSF.MicroDi.BoDiCompatibility
[a drop-in replacement for BoDi]: BoDiReplacement