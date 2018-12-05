## Object Declaration

This is how to define an object:
```
User model
```
Which is same as this Java code:
```java
public final class User {}
```
`model` is the keyword for defining a type.

## Variable

This is how to define a variable:
```
db is Database with "path"
```
Which is same as this Java code:
```java
// An instance variable in this example, but it can be plain final variable as well.
private final Database db = new Database("path");
```
In Infanino, we immediately put the variable name unlike Java.<br>
`is` is the keyword to assign a value.<br>
`with` is the keyword that represents the parameter for instantiating the Database object.<br>

## Primary Constructor

This is how to define a primary constructor:
```
User model
  It has name in Text, password in Int
```
Which is same as this Java code:
```java
public final class User {
  private final String name;
  private final int password;
  public User(final String name, final int password) {
    this.name = name;
    this.password = password;
  }
}
```
`It has` is the keyword for defining the primary constructor.<br>
`in` is the keyword for specifying the type.

## Secondary Construtor

This is how to define a secondary constructor:
```
User model
  It may have "Rin", 123
  It has name in Text, password in Int
```
Which is same as this Java code:
```java
public final class User {
  private final String name;
  private final int password;

  // Secondary Constructor.
  public User() {
    this("Rin", 123);
  }

  // Primary Constructor.
  public User(final String name, final int password) {
    this.name = name;
    this.password = password;
  }
}
```
`It may have` is the keyword for defining secondary constructors.

## Void Method

This is how to define a void method:
```
It prints with media in Media
```
Which is same as this Java code:
```java
public void prints(final Media media) {}
```
`It` is the keyword for defining a void method.

## Return Method (except boolean value)

This is how to define a method that returns something other than boolean value:
```
It gives money in Int with amount in Int
```
Which is same as this Java code:
```java
public int money(final int amount) {}
```
`It gives` is the keyword for defining a return method.
