All Objects live on the Heap-Garbage Collectible Heap
Three things that prevent can prvenet a class from being sub-classed
-> Marking the class with modifier final
-> Class made non-public (default) can only be sub classed by classes within that package.
-> If the class has its constructor marked private.
To prevent a class from being instantiated- "abstract" keyword and they must be extented.
-An abstract class can have abstract and non abstract methods 
-It can also static variables.
Besides classes, methods can be marked as abstract. 
An abstract method:
*has no body, so no curly braces-just declaration with semi-colon
*must be overwritten
**If we declare an abstract method, we must mark the class abstract as well. we cant have abstract method in a non abstract class**
A constructor can have either super() or this(), but not both---Test required
--Static methods are called using the class name, although static methods can be called using instance variable which is not encouraged.
--