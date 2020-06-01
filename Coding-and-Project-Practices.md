## Naming Conventions

***
For this project the team agreed that for code to be easily understandable by all members we would need to follow a strongly defined suite of naming protocols. We decided to follow widely used industry naming conventions as well as using some guidance from Microsoft's C# naming conventions. The agreed upon naming conventions are as follows: 

* Private Fields -  '_' + Lower Camelcase _(i.e. _privateField)_
* Public/Protected/Internal Fields - Upper Camelcase _(i.e. MyField)_
* Local Variables - Lower Camelcase _(i.e. localInt)_
* Parameter - Lower Camelcase _(i.e. parameterName)_
* Class - Upper Camelcase _(i.e. MyCounterClass)_
* Method - Upper Camelcase _(i.e. MyMethod)_
* Interface - 'I' + Upper Camelcase _(i.e. IMyInterface)_
* Property- Upper Camelcase _(i.e. MyProperty)_

## Indentation 
The team agreed that indentation would be key for clear, fast digestion of code. We agreed that every time a line of code is indented within {} it should be indented a further 3 spaces or 1 tab (8 spaces) compared to its predecessor outside of the {}.

## Layout 
### Braces/Curly Brackets ({})
When a Method, Class or set of statements is declared the initial { will be located on the same line as the reason for it being there, however no further code will be permitted on that line and must be entered on the next line. For example:

public void FindItem() {
   items.locate();
}

## Commenting Standards
Developers are expected to aim for at least one comment per method or class declaration. Seeing as all 3 out of 4 developers are working with Unity for the first time it will be key to make sure they can understand others code without having to spend hours researching it themselves. 

* // // = Single Line Comment Syntax
* /* */ = Single Line Comment Syntax

## Further Reference/Coding Standards
For further references to coding standards and recommended practices members of the team should refer to Microsoft's C# Documentation. 
* Microsoft C# Coding Conventions (https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)
* Microsoft C# General Documentation (https://docs.microsoft.com/en-us/dotnet/csharp/)
