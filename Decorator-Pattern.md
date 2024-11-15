One of the biggest challenges in our daily job is how to keep our code clean, easy to read, easily extendable, and understandable. 
It's a hard task, but it becomes easier following design patterns. 

In software development, design patterns are concepts that define how to write the code. They date back to as early as the 70s. The design patterns can be divided in at least 4 different categories:

* Creational patterns
* Structural patterns
* Behavioral patterns
* Concurrency patterns

Today's specific topic is about the **decorator pattern**, which is one of the structural design patterns. Let's take a closer look together.

# What is a Decorator Design Pattern?

The decorator pattern allows you to add new behavior to existing objects, extending their functionalities, without touching or affecting the behavior of other objects of the same type. It's done by creating a set of **decorator** classes to wrap concrete components. It follows the open/closed principle, as well as the single responsibility principle.

# Analogy

Before we dive in technically, let's take a step back and find a good example on what could resemble to the decorator pattern.

Consider yourself going out in a cold day, and since you're cold, you'll put on a sweater to keep you warm. However, when you step outside, you feel even colder, so you wrap yourself with a jacket. Later on, the cold hits you harder, and you'll wrap yourself with an additional scarf. 

The sweater, the jacket, and the scarf are decorating you and extending your behavior, however, they aren't part of you, and they are easily added or removed, without affecting each others. 

# Concept

Let's take a look at the conceptual structure of the decorator pattern:

![decorator diagram](https://github.com/user-attachments/assets/97690b4b-4d60-4835-9093-053b9a48e37d)

* The interface is the entry point for the caller.
* The concrete component defines the default behavior of the interface, which can be extended by the decorators.
* The abstract class is the base decorator, it will contains the wrapped interface. It helps make the code cleaner with less repetitive declarations.
* The concrete decorators extends the default behavior and delegates the job to the wrapped decorator.
* The caller can wrap the component with different decorators at runtime.

### Why do we use the abstract class?

You might be asking, why did we go through an abstract class? Can we skip it? The answer is simple: yes, but better not. The abstract class is defining how your decorators should minimally behave, and it reduces the repetition of creating the wrapped field inside each and everyone of your decorators.


# Pragmatic example using the decorator pattern

Since I like to learn by doing, and I prefer to see stuff working in front of me, we'll take an example on how to use the decorator by assuming that, while working at AllPhi, we were tasked to write the back office application that would allow management to post news on the intranet easily.

## Our First Implementation

We first start by tackling the task directly.

```csharp
public interface INewsBroadcaster
{
    Task Broadcast(News news);
}
```

```csharp
public class IntranetNewsBroadcaster : INewsBroadcaster
{
    public Task Broadcast(News news)
    {
        Console.WriteLine($"News published on intranet. Title: {news.Title}, Content: {news.Content}");
        return Task.CompletedTask;
    }
}
```

A simple interface implemented by a concrete component, which can be injected directly into our services.
For example:

```csharp
var serviceProvider = BuildServiceProvider();
var newsBroadcaster = serviceProvider.GetRequiredService<INewsBroadcaster>();
await newsBroadcaster.Broadcast(new News
{
    Content = "Pretend this is a long content, please, pretty please?",
    Title = "AllPhi's upcoming Lightning talk"
});

static IServiceProvider BuildServiceProvider()
{
    var collection = new ServiceCollection();

    collection.AddTransient<INewsBroadcaster, IntranetNewsBroadcaster>();

    return collection.BuildServiceProvider();
}
```

Result:

> News published on intranet. Title: AllPhi's upcoming Lightning talk, Content: Pretend this is a long content, please, pretty please?

## Extra tasks

After the rise of the social media, we were tasked to extend the behavior of news broadcasting to include the ability to publish the news on `LinkedIn` and `Facebook`.

To keep the code clean, and to follow the coding principles, we decide to implement the extra tasks using the decorator pattern.

We first start by declaring the abstract decorator:

```csharp
public abstract class BaseNewsBroadcasterDecorator : INewsBroadcaster
{
    private readonly INewsBroadcaster _newsBroadcaster;

    protected BaseNewsBroadcasterDecorator(INewsBroadcaster newsBroadcaster)
    {
        _newsBroadcaster = newsBroadcaster;
    }

    public Task Broadcast(News news)
    {
        return _newsBroadcaster.Broadcast(news);
    }
}
```

You can see how we have defined our base decorator, that will wrap the existing component.  

Then we proceed by creating the concrete decorators for both `Facebook` and `LinkedIn`:

```csharp
public class LinkedInNewsBroadcasterDecorator : BaseNewsBroadcasterDecorator
{
    public LinkedInNewsBroadcasterDecorator(INewsBroadcaster newsBroadcaster) : base(newsBroadcaster)
    {
    }

    public override Task Broadcast(News news)
    {
        //Get LinkedIn credentials
        //Call their API

        Console.WriteLine($"News published to LinkedIn: {news.Title}\n{news.Content}");
        return base.Broadcast(news);
    }
}
```

```csharp
public class FacebookNewsBroadcasterDecorator : BaseNewsBroadcasterDecorator
{
    public FacebookNewsBroadcasterDecorator(INewsBroadcaster newsBroadcaster) : base(newsBroadcaster)
    {
    }

    public override Task Broadcast(News news)
    {
        //Get Facebook credentials
        //Call the API

        Console.WriteLine($"Posted to facebook: {news.Title}{Environment.NewLine}{news.Content}");
        return base.Broadcast(news);
    }
}
```

As you can see above, we didn't need to touch or modify our previously created interface and intranet publisher, all we had to do is create new classes, as decorators, and wrap the same interface inside each one of them. On top of that, each decorator can have his own behavior, without impacting other decorators.

## How to change our service provider registration?

Now that we created the decorators, we need to register them correctly.
One of the ways to do this is using anonymous function during the registration process, and our new service provider builder will look like this:

```csharp
static IServiceProvider BuildServiceProvider()
{
    return new ServiceCollection()
    .AddTransient<INewsBroadcaster>((_) => new LinkedInNewsBroadcasterDecorator(new FacebookNewsBroadcasterDecorator(new IntranetNewsBroadcaster())))
    .BuildServiceProvider();
}
```

This doesn't look very nice but it's usable.  
I suggest using [Scrutor Library](https://github.com/khellang/Scrutor) which allows you to use a `.Decorate<>` extension method, that looks like this:

```csharp
static IServiceProvider BuildServiceProvider()
{
    return new ServiceCollection()
    .AddTransient<INewsBroadcaster, IntranetNewsBroadcaster>() //start by the concrete component
    .Decorate<INewsBroadcaster, FacebookNewsBroadcasterDecorator>() //decorate your interface with the concrete decorators
    .Decorate<INewsBroadcaster, LinkedInNewsBroadcasterDecorator>() 
    .BuildServiceProvider();
}
```

This looks a little cleaner, and it will be easier to edit later on in case you need to swap the order of execution or remove one of the decorators.

Running our app now provides us with the follow result:

> News published to LinkedIn: AllPhi's upcoming Lightning talk  
> Pretend this is a long content, please, pretty please?  
> Posted to facebook: AllPhi's upcoming Lightning talk  
> Pretend this is a long content, please, pretty please?  
> News published on intranet. Title: AllPhi's upcoming Lightning talk, Content: Pretend this is a long content, please, pretty please?


### Runtime decorations

One of the advantages of the decorator is the ability to add or remove decorators at runtime.  
This is achieved by either combining multiple patterns to create your `INewsBroadcaster` explicitly depending on the input, or probably by encapsulating some logic within the decorator itself to skip its own behavior without affecting other decorators behavior, nor the concrete component behavior.

# Final Thoughts

## Advantages

* Extend behaviors without much troubles, and without affecting previous behaviors.
* Dynamically add or remove decorators during runtime.
* Applies Single Responsibility Principle.
* Applies Open-Closed Principle.
* Doesn't break the code that uses the decorated type. 
* It has a clear structured design.

## Disadvantages

* It can become complex with increased number of decorators, whether to follow the order of execution (if needed), or navigating the codebase to debug.
* Without a proper library, the current way of configuring the wrapper stack can become pretty ugly.


***

There it is, all what you need to know about the decorator pattern.

The demo code could be found [here](https://github.com/tiger4589/decorator-pattern).