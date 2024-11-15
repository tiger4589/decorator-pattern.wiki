One of the biggest challenges in our daily job is keeping our code clean, easy to read, extendable, and understandable. It's a difficult task, but it becomes easier when following design patterns. 

In software development, design patterns are concepts that define how to write code. They date back to as early as the 1970s. Design patterns can be divided into at least four different categories:

* Creational patterns
* Structural patterns
* Behavioral patterns
* Concurrency patterns

Today's specific topic is the **decorator pattern**, which is one of the structural design patterns. Let's take a closer look together.

# What is a Decorator Design Pattern?

The decorator pattern allows you to add new behavior to existing objects, extending their functionalities, without affecting the behavior of other objects of the same type. It's done by creating a set of **decorator** classes to wrap concrete components. This pattern follows the open-closed principle and the single responsibility principle.

# Analogy

Before diving into the technical details, let's use an analogy to illustrate the decorator pattern.

Consider going out on a cold day. To stay warm, you put on a sweater. When you step outside, you feel even colder, so you add a jacket. Later, you wrap yourself with a scarf for extra warmth.

The sweater, jacket, and scarf are decorating you and extending your behavior, but they aren't part of you. They can be easily added or removed without affecting each other.

# Concept

Here's a conceptual structure of the decorator pattern:

![decorator diagram](https://github.com/user-attachments/assets/97690b4b-4d60-4835-9093-053b9a48e37d)

* IInterface: The entry point for the caller.
* Concrete Component: Defines the default behavior of the interface, which can be extended by the decorators.
* Abstract Decorator: The base decorator that contains the wrapped interface. It helps make the code cleaner with fewer repetitive declarations.
* Concrete decorator: Extends the default behavior and delegate the job to the wrapped decorator.
* The caller can wrap the component with different decorators at runtime.

### Why use the abstract class?

You might be asking, why use an abstract class? Can we skip it? The answer is simple: yes, but it's better not to. The abstract class defines how your decorators should minimally behave and reduces the repetition of creating the wrapped field inside each of your decorators.


# Pragmatic example using the decorator pattern

Since I like to learn by doing and prefer to see things working, let's take an example of using the decorator pattern. Assume that while working at AllPhi, we were tasked with writing a back office application that would allow management to post news on the intranet easily.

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

With the rise of the social media, we were tasked with extending the behavior of news broadcasting to include publishing news on `LinkedIn` and `Facebook`.

To keep the code clean and follow coding principles, we decide to implement the extra tasks using the **decorator pattern**.

First, we declare the abstract decorator:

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

This defines our base decorator that wraps the existing component.  

Next, we create the concrete decorators for both `Facebook` and `LinkedIn`:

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

As you can see above, we didn't need to touch or modify our previously created interface and intranet publisher. All we had to do was create new classes as decorators and wrap the same interface inside each one of them. Each decorator can have his own behavior without impacting other decorators.

## How to change our service provider registration?

Now that we've created the decorators, we need to register them correctly. One way to do this is by using anonymous functions during the registration process. Our new service provider builder will look like this:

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

This looks cleaner and will be easier to edit later if you need to swap the order of execution or remove one of the decorators.

Running our app now provides us with the follow result:

> News published to LinkedIn: AllPhi's upcoming Lightning talk  
> Pretend this is a long content, please, pretty please?  
> Posted to facebook: AllPhi's upcoming Lightning talk  
> Pretend this is a long content, please, pretty please?  
> News published on intranet. Title: AllPhi's upcoming Lightning talk, Content: Pretend this is a long content, please, pretty please?


### Runtime decorations

One of the advantages of the decorator pattern is the ability to add or remove decorators at runtime.  
This can be achieved by either combining multiple patterns to create your `INewsBroadcaster` explicitly depending on the input, or by encapsulating some logic within the decorator itself to skip its own behavior without affecting other decorators or the concrete component behavior.

# Final Thoughts

## Advantages

* Extend behaviors without much trouble and without affecting previous behaviors.
* Dynamically add or remove decorators during runtime.
* Applies the Single Responsibility Principle.
* Applies the Open-Closed Principle.
* Doesn't break the code that already uses the decorated type. 
* It has a clear structured design.

## Disadvantages

* It can become complex with an increased number of decorators, whether to follow the order of execution (if needed), or navigating the codebase to debug.
* Without a proper library, the current way of configuring the wrapper stack can become quite messy.


***

There you have it—everything you need to know about the decorator pattern.

The demo code can be found [here](https://github.com/tiger4589/decorator-pattern).