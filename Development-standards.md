## Basics
* Fix warnings whenever possible. Only unavoidable warnings are acceptable.
* Do not use deprecated APIs. Calls to deprecated methods must be reduced over time, never increased.
* Always chain exceptions, i.e. pass the original  exception to the constructor of the new exception. Never discard a caught exception.
* No console output. Do not use System.out.println(...), e.printStackTrace() etc.
* Follow established patterns and conventions. For example: Java package and Maven module names are lower case; Methods that return collection types never return null; etc.
* Maintain consistent ordering of declarations. For example: Error code enum constants are ordered by code; Dependencies in pom.xml files are ordered alphabetically within groups; etc.

## Question and Answers

### General

Q: I am adding a constant to a class. What are the considerations ?

A: First, if the content is text intended to be shown to users then do not create a constant. Instead add a message to a properties file.

Otherwise, in most cases an enum type is preferred.
1. Check for an existing enum that meets your needs.
2. If no enum exists, and you expect the constant to be required outside your class(i.e: it is public), then create a new enum.
3. Otherwise, declare a nested enum within the class.
4. In simple cases, declare a **private static final** field instead of an enum.

Q: I am adding a field to a class. Where should it go ?

A: Do not simply append the new field without consideration. Assess the existing fields and then insert the new field in a well position.
* Are the fields categorised into groups ?
* Is there a logical sequence? For example firstname, middle name and last name ?
* Are the fields in alphabetical order ? Are they in alphabetical order within groups ?

Remember to insert getters and setters in the same sequence as field declarations.

Q: I am injecting an EJB into a class. What annotation should be used ?

A: Use @Inject. Do not use @EJB.

Q: I am injecting a bean into a class. WHat access modifier should be used ?

A: Declare the field with package scope, i.e. no access modifier:
* It is better for testing. A private field without a setter can be problematic when setting up test cases.
* Readability is improved. The declaration reads cleanly without an access modifier, and the line is shorter.

Q: I am adding serialVersionUID to a class. What value should i assign?

A: private static final long serialVersionUID = 1L;

Q: Should package names be plural?

A: No, Package names are singular. For example a.b.c.mapper is a package name for mapper classes. Do not use a.b.c.mappers.

Q: Should class names be plural ?

A: No. Class names are singular. Plural class names lead to difficulty when naming collections.

Q: How do i capitalize all uppercase brandnames or acronyms in class/method/variable names?

A: Treat them as a word and capitalize appropriately. No exceptions.

Q: I am declaring a list of widgets. Do i name the field/variable widgets  or widgetList ?

A: Name it widgets. Collections should have plural names. Avoid using the collection type as a prefix or suffix.

Q: Should i use prefixes such as 'm' for a member field, 'p' for a parameter, and 's' for static ?
 


