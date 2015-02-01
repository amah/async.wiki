Async4j is a lightweigth library that provide a set of tools to write asynchronous program on the JVM. It is based on callback completion handler model and build a set of control structure such as 'for loop' or 'try catch finally'  to write  readalble and maintainable asynchronous code. It also provides the 'parallel for loop' construct with support of flow control that ease the parallelisation of processing. The combination of asynchronous programming model and parallelism is the foundation of high performant and responsive applications while making effitient use of system resources.

async4j library is written in Java language and can be used as is from most of jvm languages. However, a specific port is written for Scala to take advantage of languge expressiveness and facilties it provides to define domain specific language. This document describes concepts and patterns as implemented in Java first. The section 'Scala' explain scala specifities.


## Build the code
async4j use Maven build system currently so the just checkout the code an run `mvn install`
```
git clone https://github.com/amah/async.git
cd async
mvn install
```

## Download
As the project it is not yet released, it is available from snapshot repository only.
So you may need to add explicitly following declaration to your maven settings.xml or project pom.xml.
```
```
