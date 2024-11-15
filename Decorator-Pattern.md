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


