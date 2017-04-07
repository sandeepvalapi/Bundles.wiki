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

A: Do not simply append the new field without consideration. Assess the existing fields and then insert the new field in a 



