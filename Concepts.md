When you write code to tell Pettswood how to examine your domain, you are writing **Concepts**. These are usually short, simple classes that translate between the Strings in an HTML document and the domain types of your system, and execute the pieces of your codebase you wish to test.

A single Concept may allow you to parse several types of HTML table.

### Probes - how a Concept interacts with your system
Concepts use **Probes** to poke and prod at your system. Probes come in two forms:
* **Doers** are setup Probes, and may, for example, send messages or remember data values.
* **Diggers** are assertions, and extract a String value from your system, to compare with the expected value.


### Mixins - libraries of Concepts
A **Mixin** groups together similar Concepts. You might group by domain ("TradeWorkflow") or layer ("Caching").

