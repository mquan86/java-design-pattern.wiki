# Pattern
Decouple an abstraction from its implementation so that the two can vary independently. 

Recognized by an abstraction structure object between implementations.

![](https://github.com/mquan86/java-design-pattern/blob/master/src/main/resources/com/mquan86/pattern/structural/bridge/BridgeDiagram.png)

# Example
Our application is a cross-platform application. It works on both Windows and Linux. Therefore, our button drawing API must be independent from the OS implementation.

![](https://github.com/mquan86/java-design-pattern/blob/master/src/main/resources/com/mquan86/pattern/structural/bridge/example/BridgeDiagram.png)