### Add the library and test framework

```scala
libraryDependencies += "com.github.agmenc" %% "pettswood" % "0.0.22" % "test" withSources()

testFrameworks += new TestFramework("org.pettswood.runners.sbt.PettswoodFramework")
```

### Create an integration hook anywhere in src/test/scala

```
import org.pettswood.runners.sbt.SbtIntegrationHook

class PettswoodSbt extends SbtIntegrationHook
```