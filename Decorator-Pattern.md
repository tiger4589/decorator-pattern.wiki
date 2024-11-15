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

# Pragmatic example using the decorator pattern

Since I like to learn by doing, and I prefer to see stuff working in front of me, we'll take an example on how to use the decorator by assuming that while working at AllPhi, we were tasked to write the back office application that would allow management to post news on the intranet easily.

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

## Extra tasks

After the rise of the social media, we were tasked to extend the behavior of news broadcasting to include both `LinkedIn` and `Facebook`.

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

Then we proceed by created the concrete decorators for both `Facebook` and `LinkedIn`:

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

As you can see above, we didn't need to touch or modify our previously created interface and intranet publisher, all we had to do is create new classes, as decorators, and wrap the same interface inside each one of them.

### Why do we use the abstract class?

You might be asking, why did we go through an abstract class? Can we skip it? The answer is simple: yes, but better not. The abstract class is defining how your decorators should minimally behave, and it reduces the repetition of creating the wrapped field inside each and everyone of your decorators.





