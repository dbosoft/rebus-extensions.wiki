# Why?

To configure rebus you normally have to use the Configure methods provided by Rebus. For example:

```csharp
Configure.With(someContainerAdapter)
    .Logging(l => l.Serilog())
    .Transport(t => t.UseMsmq("myInputQueue"))
    .Routing(r => r.TypeBased().MapAssemblyOf<SomeMessageType>("anotherInputQueue"))
    .Start();
```

With Rebus.Configuration you can now configure rebus like this:

```csharp
Configure.With(someContainerAdapter)
    .Logging(l => l.Serilog())
    .Transport(serviceProvider.GetRequiredService<IRebusConfigurer<ITransport>>())
    .Routing(r => r.TypeBased().MapAssemblyOf<SomeMessageType>("anotherInputQueue"))
    .Start();
```

So transport configuration is injected via dependency injection. 


