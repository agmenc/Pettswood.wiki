[Karnaugh Maps]: http://en.wikipedia.org/wiki/Karnaugh_map

Avoid imperative do-this-then-do-that tests. Use the graphical layout of tables to represent permutations and combinations that are meaningful to the business. For example, rather than writing a separate test case for each workflow scenario in a trading system, capture all the scenarios in one table.

**Makes sense to a coder** (but still messy)
'''scala
'''

**Verbosity gone mad**
Insert tables here

**Simple and powerful**
Insert table here

Benefits:
* The business can compare behaviours more easily when they are displayed graphically
* Behaviours can be analysed logically. For example, we can apply tools such as truth tables and [Karnaugh Maps], more commonly used to design digital circuitry. 
* It is easier to add a row to a table than it is to copy-and-paste an entire test and change some of the values slightly.

Example:
```scala
package org.pettswood.specification.concepts

import org.pettswood._

class Maths extends Concept with MultiRow {

  val calculator = new Calculator
  var keyPresses = List.empty[String]

  override def initialiseRow() { keyPresses = List.empty[String] }

  def columns = {
    case "a" | "f" | "b" => CalculationAssembler
    case "=" => CalculationPerformer
  }

  case class CalculationAssembler(text: String) extends Doer {keyPresses = text :: keyPresses}
  case class CalculationPerformer(text: String) extends Digger {def actual = calculator.calculate(keyPresses)}
}
```
