[Hand-wavy explanation]: http://agmenc.github.com/Pettswood/index.html

### Specs
Specs are expressed as tables in HTML files. When they are executed, colour is used to highlight passing and failing assertions within the test. To understand where specs are useful, and how they are processed, see the [Hand-wavy explanation].

### Concepts
When you write code to tell Pettswood how to examine your domain, you are writing **Concepts**. These are usually short, simple classes that convert from the Strings in an HTML document to the domain types of your system, then execute the pieces of your codebase you wish to test.

A single Concept may allow you to parse several types of HTML table.

### Probes
**Concepts** use **Probes** to poke and prod at your system. Probes come in two forms:
* **Doers** are setup Probes, and may, for example, send messages or remember data values.
* **Diggers** are assertions, and extract a String value from your system, to compare with the expected value.

### Mixins
### MultiRow