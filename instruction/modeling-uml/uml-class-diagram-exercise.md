# UML Class Diagram Exercise

> **AI usage for this assignment is Level 1 — Reference** (see the [AI Usage Level Definitions](https://cs.byu.edu/department/ai-policy)), the course default: AI helps you learn, but it never sees your work.

Complete the following exercise using software such as [Lucidchart](https://www.lucidchart.com/) or [draw.io](https://app.diagrams.net/) and submit your work on Canvas.

For common questions, see the [UML FAQ](./uml-faq.md).

## Diagram Software

For this exercise, you will be creating a class diagram, as described in the pre-class readings and the [UML Class Diagrams slides](https://docs.google.com/presentation/d/1FQBFRrd0z07_yPDfjrGT_HD3C_p1uASdIZWyRa4Vefo/edit?usp=sharing). Use diagramming software rather than drawing by hand or using image editing software. If you don't know what to use, we recommend [Lucidchart](https://www.lucidchart.com/) or [draw.io](https://app.diagrams.net/). Draw.io is free, and you can [set up a free Lucid student account](https://help.lucid.co/hc/en-us/articles/360049831771-Sign-up-for-a-free-Educational-account) to get access to all of the features you will need for this class. Both tools include a UML shape library.

## Description

A food delivery application lets customers order food from a restaurant's menu. Read the description carefully. It tells you everything you need to know about each class and how the classes are related, but it does not tell you which UML relationship to use. Deciding that is part of the exercise.

### Menus and menu items

A **MenuItem** represents one food item a restaurant sells. It has a name (string) and a price (number), and a public `getPrice()` method that returns the price.

A **Menu** (e.g., "Lunch" or "Dinner") has a name (string) and public `addItem(item: MenuItem)` and `removeItem(item: MenuItem)` methods. The restaurant creates its menu items first, and then adds existing menu items to its menus. A menu keeps a list of its menu items, but a menu item does not know which menus it is on. Every menu contains at least one menu item. The same menu item may appear on any number of menus (e.g., a salad on both the lunch and dinner menus), or on no menu at all while it is temporarily unavailable. Removing an item from a menu, or deleting a menu entirely, does not delete the menu item.

### Customers

A **Customer** has a name, an email address, and a phone number (all strings).

### Payment methods

Customers pay using saved payment methods. **PaymentMethod** is an abstract class. Every payment method has a nickname (string) that the customer chooses (e.g., "Work card"), a public `getNickname()` method that returns it, and a public abstract `charge(amount: number): boolean` method that returns whether the charge succeeded. There are two kinds of payment method:

- A **CreditCard** has a card number (string) and an expiration date (Date). It implements `charge` by contacting the card network.
- A **GiftCard** has a gift card code (string) and a balance (number). It implements `charge` by subtracting the amount from its balance, and it has a public `getBalance()` method.

A customer adds a payment method by calling the public `addCreditCard(nickname: string, cardNumber: string, expirationDate: Date)` or `addGiftCard(nickname: string, code: string, balance: number)` method. Inside these methods, the Customer creates the new CreditCard or GiftCard object and stores it in its list of saved payment methods. A customer may have no saved payment methods, or many. A payment method object belongs to exactly one customer, is never transferred to another customer, and is deleted when that customer's account is deleted.

### Orders

An **Order** has an order number (number), a status (string), and the date and time it was placed (Date). Each order is placed by exactly one customer, and a customer may place any number of orders over time. The order keeps a reference to the customer who placed it, and the customer keeps a list of all of their orders (returned by the Customer's public `getOrderHistory(): Order[]` method).

When an Order is created, it is given the PaymentMethod (one of the customer's saved payment methods) that will be used to pay for it. When the customer submits the order by calling the Order's public `submit(): boolean` method, the Order calls `charge` on that payment method, passing it the order total. Many orders may be paid for with the same payment method.

### Order items

Food is added to an order by calling the Order's public `addItem(menuItem: MenuItem, quantity: number)` method. Inside this method, the Order creates a new **OrderItem** object and adds it to its list of items. An OrderItem has a quantity (number) and special instructions (string), and a public `getSubtotal(): number` method. To compute its subtotal, an OrderItem calls `getPrice()` on the MenuItem it was created for and multiplies the result by its quantity. Each OrderItem refers to exactly one MenuItem, and the same MenuItem may be referred to by any number of OrderItems in any number of orders.

An order must contain at least one item before it can be submitted. An OrderItem belongs to exactly one order, is never moved to a different order, and is deleted when its order is deleted. The Order's public `getTotal(): number` method adds up the subtotals of all of its items.

### Notifications

Customers are notified when the status of their order changes. **Notifier** is an interface with a single method, `notify(customer: Customer, message: string): void`. Two classes implement it:

- **EmailNotifier** sends the message to the customer's email address. It has a private `smtpServer` (string) attribute.
- **TextMessageNotifier** sends the message to the customer's phone number. It has a private `smsGatewayUrl` (string) attribute.

The application creates a single Notifier object when it starts up and passes that same object to every Order when the order is created. Whenever an order's status changes, the Order calls `notify` on its Notifier. The Notifier does not know about any orders.

### Visibility

Unless the description says otherwise, all attributes are private and all methods are public.

## Class Diagram

Create a design-level class diagram that shows every class and interface in the description, with the attributes and methods described, and the relationships between them. Follow these requirements:

### Classes and interfaces

1. Draw each class as a box with three sections: the class name, the attributes, and the methods (see the "Classes At the Design Level" slide).
2. Show visibility for every attribute and method using `+` (public), `-` (private), or `#` (protected).
3. Write attributes as `- name: Type` and methods as `+ methodName(paramName: Type): ReturnType`. You may omit the return type for methods that return `void`. Do not show constructors.
4. Show `PaymentMethod` as an abstract class by writing its name in *italics* or adding `{abstract}` after its name. Show its abstract `charge` method the same way. (See "Interfaces and Abstract Classes" in Chapter 5 of UML Distilled.)
5. Show `Notifier` as an interface by writing `«interface»` above its name. An interface has no attributes section.
6. Only show attributes for values whose types are not classes in this diagram (strings, numbers, and Dates). A reference to another class in the diagram must be shown as a relationship line, **not** as an attribute. Do not show it both ways. For example, do not give Order an `items: OrderItem[]` attribute. Show the relationship between Order and OrderItem instead.
7. In a subclass or implementing class, show the methods it overrides or implements (e.g., `charge` in both CreditCard and GiftCard), but do not repeat attributes or methods it simply inherits.

### Relationships

Use only the following kinds of relationships. Choose the correct one for each pair of related classes based on the description.

| Relationship | Notation | When to use it |
| :--- | :--- | :--- |
| Generalization (inheritance) | Solid line with a hollow (unfilled) triangle pointing to the superclass | A class extends another class |
| Realization (interface implementation) | Dashed line with a hollow (unfilled) triangle pointing to the interface | A class implements an interface |
| Composition | Solid line with a filled diamond on the "whole" end | The "whole" creates and owns the "part"; the part belongs to only one whole, is never shared or transferred, and is deleted with the whole |
| Aggregation | Solid line with a hollow (unfilled) diamond on the "whole" end | The "part" is a subpart of the "whole," but it exists independently of the whole: it can be shared by more than one whole, and it is not deleted when it is removed from the whole or when the whole is deleted |
| Association | Solid line, with an open arrowhead on one end if it can be navigated in only one direction (a directed association) | One class has a reference to another class, and neither composition nor aggregation applies. **Delegation**, where one class keeps a reference to another class so that it can call that class's methods to do part of its work, is shown as a directed association pointing toward the class being delegated to. |

- Pay particular attention to the difference between composition and aggregation. Both describe a whole made up of parts; the description tells you how the parts are created, shared, and deleted, which determines which one to use.
- Compositions and aggregations do not need arrowheads.
- Do not show dependencies (dashed arrows), constraints, or notes.

### Labels (association names)

- **Name every association, including delegations**, using a short verb phrase that reads correctly as a sentence (e.g., the "Child / Mother / has" association on the "Associations" slide reads "Mother has Child"). If the name reads from right to left or bottom to top, add a small arrow next to the name to show which way to read it.
- Do not name whole/part relationships (compositions and aggregations), generalizations, or realizations. The diamond or triangle already tells the reader what the relationship means.

### Multiplicity (cardinality)

- **Associations (including delegations):** show a multiplicity on **both** ends.
- **Aggregations:** show a multiplicity on **both** ends (see the Company / Person example on the "Aggregation/Composition" slide).
- **Compositions:** show a multiplicity on the "part" end only. Leave the diamond end blank. It is always 1 (see the "Aggregation/Composition" slide).
- **Generalizations and realizations:** no multiplicities.
- Use the standard forms: `1`, `0..1`, `*` (or `0..*`), and `1..*`. Determine each multiplicity from the description. For example, an order "must contain at least one item," which is `1..*`, not `*`.

### Layout

- Keep the diagram readable. Avoid crossing lines where you can, and place superclasses and interfaces above the classes that extend or implement them.
- Make sure every multiplicity and name is clearly next to the line and the end it belongs to.

## Submission

Submit your diagram to Canvas as a PDF or SVG.
