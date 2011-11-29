* Modify your build.sbt:
```
    
    // Add my little github repo (I'm still waiting to hear back from scala-tools about hosting ...)
    resolvers += "Pettswood on Github" at "https://github.com/agmenc/Pettswood/raw/master/releases/"
    
    // Add Pettswood library dependency
    libraryDependencies ++= Seq(
        ...
        "org.pettswood" %% "pettswood" % "0.0.1" withSources(),
        ...
    )
    
    // Tell sbt that the "test" task should also run Pettswood tests
    testFrameworks += new TestFramework("org.pettswood.runners.PettswoodFramework")
    
```
* Create a test. Use "What is Pettswood?.html" as a starting point.
* Copy the pettswood.css to the target directory (yes, I know I need to automate that)
* Write the Concepts to interpret the test. Use the code snippets in "What is Pettswood.html" as a starting point.


