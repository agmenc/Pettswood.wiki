### Add the library and test framework

```scala
libraryDependencies += "com.github.agmenc" %% "pettswood" % "0.1.0" % "test" withSources()

testFrameworks += new TestFramework("org.pettswood.runners.sbt.PettswoodFramework")
```
_These must go inside the Project description, if using the Build.scala style._

### Create an integration hook anywhere in src/test/scala

```
import org.pettswood.runners.sbt.SbtIntegrationHook

class PettswoodSbt extends SbtIntegrationHook
```