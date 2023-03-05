### ### For a high level  overview of how to work with this library we will use sample application that is part of the repository.

Central concept we will work with is an aggregate root. Before we start let's first define what aggregate consists of as that will make it easier to follow along. In DDD terminology an aggregate is an entity. Entity has 3 attributes: never-changing identity, state and behavior. 
Identity is represented by aggregate Id, usually `Guid`, but can also be number or string as well.
Behavior is represented by public methods. 
State represents values that mutate when behavior is invoked on the aggregate.
We treat state as an explicit type and internal to aggregate. This enables some pretty sophisticated patterns of testing, encapsulation and snapshotting that we will talk about later.

### Bare bones aggregate definition
```C#
public partial class ShoppingCart : Aggregate<Guid, ShoppingCart.State>{}

public partial class ShoppingCart
{
    public class State : AggregateState<Guid>{}
}
```
Let’s unpack code  above. We are defining an aggregate `ShoppingCart` that has a identifier (Id) of type `Guid` and has an internal state represented by type `ShoppingCart.State`. For maintainability, internal aggregate state is defined in a separate file, hence partial class.

### Creating instance of the aggregate

```C#
    public static ShoppingCart Process(OpenShoppingCart command)
    {
        return new ShoppingCart(command.CartId, command.ClientId);
    }

    private ShoppingCart(
        GuidId id,
        GuidId clientId)
    {
        var @event = new ShoppingCartOpened(id, clientId);

        this.RaiseEvent(@event);
    }
```
It is best practice to expose static factory method to create instance. You could call it `Create` and provide input parameters. However, my preferred approach is to just pass the domain command to aggregate. This command processing method then calls a private constructor that "raises" an event. 
At this point you are probably wondering, how was state changed and what sets an Id?

### Changing state of the aggregate

To change state of the aggregate you need to add an `Apply` method to `State` that accepts event and mutates state. NOTE: method must be called `Apply` in order to properly re-construct aggregate from persistent storage. `Apply` method must not have any business logic, and should just mutate state.

```C#
public partial class ShoppingCart
{
    public class State : AggregateState<Guid>
    {
        public Guid ClientId { get; set; }

        public ShoppingCartStatus Status { get; set; }

        public List<PricedProductItem> ProductItems { get; set; } = new();

        public decimal TotalPrice => this.ProductItems.Sum(pi => pi.TotalPrice);

        public void Apply(ShoppingCartOpened @event)
        {
            this.SetId(@event.CartId);

            this.ClientId = @event.ClientId;
            this.ProductItems = new List<PricedProductItem>(4);
            this.Status = ShoppingCartStatus.Pending;
        }
    }
}
```
### Setting identity of the aggregate

In order to set identity of the aggregate, `SetId` method must be called. You should call this method for `Create` type event; however, method is idempotent and will not throw, unless you try to change identity of the aggregate.

### Getting state of the aggregate

Sometimes it is necessary to get the internal state of the aggregate. This is done via the `GetState()` method, which clones the internal state of the aggregate before returning it. This is heavily used in tests to compare before and after state.

### Exposing getters on aggregate

Instead of always cloning a full state, you can expose fields by mapping it to the property on the state. Just make sure that you deep clone any mutable types, to prevent leaking of the state outside of the aggregate. A `DeepClone` convenience extension method can be used for this. You should not overuse this feature, but structure your code so that you do not have to expose state outside of the aggregate.

### Persisting aggregate

To persist aggregate you need to create an implementation of a repository.
```C#
public sealed class ShoppingCartRepository
   : AggregateRepository<Guid, ShoppingCart>,
     IShoppingCartRepository
{
   public ShoppingCartRepository(
       IAggregateStreamReader streamReader,
       IAggregateStreamWriter streamWriter)
       : base(streamReader, streamWriter)
   {
   }

   public override string StreamPrefix => "cart-";
}
```

For flexibility and performance reasons, we define prefix for the stream of events on the repository. For example, ShoppingCart with Id 123 for example will have a stream “cart-123”,  created in the  event store. This decouples stream prefix from aggregate name which can be helpful if you need to prototype something and you want to delete stream or copy stream to a new stream to fix issues in events structure for example.


### Processing commands

Command handlers are used to process commands issued against a domain. This is the write side of the CQRS process. Library provides a lightweight implementation of command dispatcher that implements mediator pattern. You can replace, if you desire with your own implementation, or you can use AOP to add additional behaviors, such as tracing to it for example. In the example below, we process OpenShoppingCart by passing that command to the Process method on the aggregate and then we save it to the repository. 

``` C#
public class OpenShoppingCartHandler: IHandleCommand<OpenShoppingCart>
{
   private readonly IShoppingCartRepository shoppingCartRepository;


   public OpenShoppingCartHandler(IShoppingCartRepository shoppingCartRepository)
   {
       this.shoppingCartRepository = shoppingCartRepository;
   }


   public async Task Handle(OpenShoppingCart command, CancellationToken ct)
   {
       var cart = ShoppingCart.Process(command);

       await this.shoppingCartRepository.Save(cart, ct);
   }
}
```

### Subscribing to events
In event-driven systems, we want to take some action when an aggregate event happens.  Maybe we want to dispatch  in-process command, send a command to a queue, transform an aggregate event into an integration event and push it into event bus etc.
All you need to do to subscribe to aggregate events is tell library which stream events you are listening to when bootstrapping and implement an event handler.  

```
        this.Services.AddEventStore(
            configuration: this.Configuration.Build(),
            eventStoreConnectionStringName: "EventStore",
            assembliesWithAggregateEvents: new[] { this.GetType().Assembly },
            subscriptionSettings: new[]
            {
                new StreamSubscriptionSettings(
                    "$ce-cart",
                    StreamPosition.Start),
            });
```

```
internal class ShoppingCartConfirmedHandler : IHandleEvent<ShoppingCartConfirmed>
{
    private readonly IAggregateStreamReader streamReader;

    public ShoppingCartConfirmedHandler(
           IAggregateStreamReader streamReader,
           IEventBus eventBus)
    {
        this.streamReader = streamReader;
        this.eventBus = eventBus;
    }

    public async Task Handle(ShoppingCartConfirmed @event, CancellationToken ct)
    {
        var events = await this.streamReader.GetEvents("cart-" + @event.CartId, ct);
        var state = new ShoppingCart.State();
        state.InitWith(events);

        // TODO: this could be pushed into ASB, Pulsar, Kafka, RabbitMQ etc.
        var cartFinalized =
            CartFinalized.Create(
                @event.CartId,
                state.ClientId,
                state.ProductItems.ToList(),
                state.TotalPrice,
                @event.ConfirmedAt
            );

        await eventBus.Publish(cartFinalized, cancellationToken);
    }
}
```






