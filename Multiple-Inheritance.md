# Multiple Inheritance

[Checkout a code example here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/1_multiple_inheritance.cpp)

Multiple Inheritance is a feature where a class can inherit from more than one class. The constructors of inherited classes are called in the same order in which they are inherited.

Multiple inheritance requires you to know how the derived classes are
actually implemented and you want to hide away and encapsulate details of implementation as much as possible.
You don't want the user of the derived class to have to know what the superclasses are doing here and
unfortunately you have to.

Another problem that can arise is the Diamond Problem.
This happens when you try to do multiple inheritance from classes
that share a base class somewhere down the line and all the methods that exist in te base class would then be inherited by the by the subclasses.
Causing then another ambiguity on the derived class.

If you really need to use it make sure that you don't implement identical methods on the superclasses.

This is usually asked on job interviews what are the downfalls of multiple inheritance.

## Exercise Expected Output

```
Constructing Machine
Constructing Instrument
Constructing Synthesizer
Playing Instrument
Starting Machine
Reseting Instrument
Reseting Machine
Destructing Synthesizer
Destructing Instrument
Destructing Machine
```
