To give a high level of how to work with this library we will use sample application that is part of the repository.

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

### Persisting aggregate







