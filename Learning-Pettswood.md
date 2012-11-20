[Hand-wavy explanation]: http://agmenc.github.com/Pettswood/index.html

### Specs
Specs are expressed as tables in HTML files. When they are executed, colour is used to highlight passing and failing assertions within the test. To understand where specs are useful, and how they are processed, see the [Hand-wavy explanation].

### Probes
**Concepts** use **Probes** to poke and prod at your system. Probes come in two forms:
* **Doers** are setup Probes, and may, for example, send messages or remember data values.
* **Diggers** are assertions, and extract a String value from your system, to compare with the expected value.

### Mixins
### MultiRow