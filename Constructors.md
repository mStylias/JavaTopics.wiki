## Definition
The constructor of a class is a block of code that is always executed when a class object is created. It is often used to instantiate some (or all) of the private fields of the object

## Basic constructor characteristics
* Constructors must have the same name as the class within which it is defined
* Constructors do not return any type
* Constructors are called only once at the time of Object creation

## Private constructor
A private constructor in Java is used in restricting object creation. It is a special instance constructor used in static member-only classes. If a constructor is declared as private, then its objects are only accessible from within the declared class. You cannot access its objects from outside the constructor class.  

#### Use cases of private constructor
* You can use it with **static members-only classes**.
* You can use it with **static utility** or **constant classes**.
* You can use it to serve **singleton classes**. (More of that in the design patterns topic)
* You can use it to **assign a name**, for instance, creation by utilising factory methods.
* You can use it to **prevent subclassing**.