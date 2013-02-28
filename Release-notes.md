## 0.0.15
Make column handler in MultiRow a PartialFunction, so that we can combine and extend them more easily.

## 0.0.14
Publish against Scala 2.10 only

## 0.0.13
Cross-publish against 2.9.1, 2.9.2 and 2.10

## 0.0.12
Fix bug that stopped nested tables from mixing well with non-nested columns.

## 0.0.11
Stop using SNAPSHOTS for releases. 

## 0.0.10
Users can specify mixin packages, by overriding or adding to PettswoodConfig.mixinPackages
Underlying exceptions that cause mixin invocation failures are displayed, rather than the (unhelpful) InvocationTargetException

## 0.0.9
Allow users to specify the location of their test files, by overriding PettswoodConfig settings in their integration hook
Generate output to the correct place on Windows
Invoked probes are now always removed from the probe stack, even when they fail
The title hyperlink now works one-way, from source to target.
