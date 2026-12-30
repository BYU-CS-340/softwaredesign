# UML Sequence Diagram Exercise

> **AI usage for this assignment is Level 1 — Reference** (see the [AI Usage Level Definitions](https://cs.byu.edu/department/ai-policy)), the course default: AI helps you learn, but it never sees your work.
  
Complete the following exercise using software such as [Lucidchart](https://www.lucidchart.com/) and submit your work on Canvas.

For common questions, see the [UML FAQ](./uml-faq.md).

## Diagram Software

For this exercise, you will be creating a sequence diagram, as described in the pre-class readings. Drawing a diagram on paper or a whiteboard can be a great way to help you visualize your application and understand its architecture, but when you present your diagram to others, hand-drawn is not usually what you want; it looks sloppy and unprofessional. Using image editing software (e.g., Microsoft Paint, Photoshop, Gimp) is usually even worse.

Fortunately, there are plenty of diagramming applications out there that you can use to produce readable, professional-looking diagrams. You are free to use any such software that you prefer to create the UML diagrams for this class. If you don't know what to use, we recommend [Lucidchart](https://www.lucidchart.com/), [draw.io](https://app.diagrams.net/), or [sequencediagram.org](https://sequencediagram.org/). Draw.io and sequencediagram.org are free. You can [set up a free Lucid student account](https://help.lucid.co/hc/en-us/articles/360049831771-Sign-up-for-a-free-Educational-account) to get access to all of the features you will need for this class. With sequencediagram.org, rather than drawing the diagram, you describe the intended diagram in a textual format, and the tool generates the visual diagram automatically.

## Description

This exercise uses the same food delivery application as the [UML Class Diagram Exercise](./uml-class-diagram-exercise.md). Everything you need for this exercise is described below, so you do not need your class diagram to complete it.

A customer has filled an **Order** with several **OrderItem** objects. Each OrderItem refers to the **MenuItem** that was ordered. The customer is paying for this order with a **GiftCard** (a concrete subclass of the abstract **PaymentMethod** class), and the application sends notifications using an **EmailNotifier** (a class that implements the **Notifier** interface). The Order has references to its customer, its payment method, and its notifier.

When the customer calls the Order's `submit(): boolean` method, the following happens:

1. The Order calls its own `getTotal(): number` method to compute the order total.
   - `getTotal()` loops over the order's items, calling `getSubtotal(): number` on each OrderItem.
   - Each OrderItem's `getSubtotal()` method calls `getPrice(): number` on its MenuItem.
2. The Order calls `charge(amount: number): boolean` on its payment method, passing it the order total. `charge` returns a boolean indicating whether the charge succeeded.
3. If the charge succeeded, the Order calls `notify(customer: Customer, message: string): void` on its notifier, passing the customer and a message.
4. `submit()` returns a boolean indicating whether the order was successfully submitted.

For this exercise, you only need to diagram the success case, where the charge succeeds.

## Sequence Diagram

Using software such as draw.io or Lucidchart, create a Sequence Diagram showing what happens when the customer calls `submit()` on the Order. Follow the [sequence diagram style guide](./sequence-diagram-style-guide.md), and in particular:

- Start with a found message (an arrow with a black circle on its left end) calling `submit()` on the Order. You do not need to show the customer as an actor.
- Show a lifeline for each object that has a method called on it. Use the concrete classes of the objects involved, not abstract classes or interfaces (see "Abstract classes and Interfaces" in the style guide).
- Show an activation for every method call, including a stacked activation for any method an object calls on itself.
- Show method arguments using their data types (e.g., `charge(number)`).
- Show return messages, with the type of value returned where there is one. See the [UML Sequence Diagram Return Value Styles](https://drive.google.com/file/d/16QJ60qM_aZ1j6kdPb2ehrAYHGVQje--o/view?usp=sharing) notes.
- Use a **loop interaction frame** for the part of the sequence that repeats, with a guard that says what it loops over. Use a single lifeline to represent all of the OrderItems (and another for their MenuItems) inside the loop.
- Show only the success case. Do not show what happens when the charge fails, and do not use an interaction frame for the success/failure condition.
- Do not show a lifeline for the Customer object. It is only passed as an argument, so no methods are called on it.

## Submission

Submit your diagram to Canvas as a PDF or SVG.
