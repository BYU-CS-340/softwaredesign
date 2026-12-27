# UML FAQ

This page collects answers to common questions about the class and sequence diagram exercises. See the [class diagram exercise](./uml-class-diagram-exercise.md), [sequence diagram exercise](./uml-sequence-diagram-exercise.md), and [sequence diagram style guide](./sequence-diagram-style-guide.md) for full requirements.

## Class Diagram FAQs

### Should a reference to another class appear as an attribute?

No. Show references to classes in the diagram as relationship lines, not as attributes. Show attributes for values such as strings, numbers, and dates.

### How do I choose between composition, aggregation, and association?

- Use **composition** when the whole creates and owns the part, the part belongs to only one whole, and the part is deleted with the whole.
- Use **aggregation** when the part is a subpart of the whole but exists independently, can be shared, and is not deleted when removed from the whole.
- Use **association** when one class references another and neither composition nor aggregation applies. Add a direction arrow when navigation is one-way.

### What multiplicities should I show?

Use the relationship description to determine how many objects can be related at each end. The exercise permits `1`, `0..1`, `*` (or `0..*`), and `1..*`. For example, if an order must contain at least one item, show `1..*` at the OrderItem end.

### Which visibility and inherited members should I include?

Show visibility for every attribute and method: `+` for public, `-` for private, or `#` for protected. In subclasses and implementing classes, include methods they override or implement, but do not repeat members they inherit.

### Can I ask the TAs to review my UML diagram?

You can ask specific questions about your diagram. The TAs cannot provide a general review of the entire UML diagram.

## Sequence Diagram FAQs

### How do I show an asynchronous call?

Use a solid message arrow for the asynchronous call. The lifeline can remain alive while its activation ends, then show a later activation when the callback runs. See the [sequence diagram style guide](./sequence-diagram-style-guide.md), and this one-minute [video about asynchronous messages](https://www.youtube.com/shorts/QRA1Xes6VDo).

### Which objects should have lifelines?

Show a lifeline for each object that has a method called on it. Use concrete classes in the sequence, even when the program uses an abstract class or interface. An actor passed only as an argument does not need a lifeline.

### How should I show method calls, returns, and repeated calls?

Label each method call with the method name and arguments. Use dashed return messages and show a return value when one exists. Add an activation for every method call, including stacked activations for self-calls. Use a loop interaction frame when a sequence of messages repeats.

