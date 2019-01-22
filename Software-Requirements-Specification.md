# Software Requirements Specification
# for Infanino

* Version 1.0.0
* [IEEE 830](http://home.agh.edu.pl/~jsw/io/IEEE830.pdf)

## Table of Contents

1. [Introduction](#1-introduction)
    1. [Purpose](#1-purpose)
    1. [Document Conventions](#12-document-conventions)
    1. [Intended Audience and Reading Suggestions](#13-intended-audience-and-reading-suggestions)
    1. [Product Scope](#14-product-scope)
    1. [References](#15-references)
1. [Overall Description](#2-overall-description)
    1. [Product Perspective](#21-product-perspective)
    1. [Product Functions](#22-product-functions)
    1. [User Classes and Characteristics](#23-user-classes-and-characteristics)
    1. [Operating Environment](#24-operating-environment)
    1. [Design and Implementation Constraints](#25-design-and-implementation-constraints)
    1. [User Documentation](#26-user-documentation)
    1. [Assumptions and Dependencies](#27-assumptions-and-dependencies)
1. [External Interface Requirements](#3-external-interface-requirements)
    1. [User Interfaces](#31-user-interfaces)
    1. [Hardware Interfaces](#32-hardware-interfaces)
    1. [Software Interfaces](#33-software-interfaces)
    1. [Communications Interfaces](#34-communications-interfaces)
1. [System Features](#4-system-features)
    1. [Behavioral Polymorphism](#41-behavioral-polymorphism)
    1. [Language Syntax](#42-language-syntax)
    1. [Static Analysis](#43-static-analysis)
1. [Other Nonfunctional Requirements](#5-other-nonfunctional-requirements)
    1. [Performance Requirements](#51-performance-requirements)
    1. [Safety Requirements](#52-safety-requirements)
    1. [Security Requirements.](#53-security-requirements)
    1. [Software Quality Attributes](#54-software-quality-attributes)
    1. [Business Rules](#55-business-rules)
1. [Other Requirements](#6-other-requirements)
* [Appendix A: Glossary](#appendix-a-glossary)
* [Appendix B: Analysis Models](#appendix-b-analysis-models)
* [Appendix C: To Be Determined List](#appendix-c-to-be-determined-list)

## 1. Introduction

### 1. Purpose

We want to create a programming language that is designed to create maintainable software.

### 1.2 Document Conventions

| Term | Definition | Example |
| ------------- |:-------------:| -----:|
| CI | Continuous Integration | [Travis-CI](https://travis-ci.org/) |
| IDE | Integrated Development Environment | [Eclipse](https://www.eclipse.org/) |
| Transpiler | A translator that converts from language A to language B | [Kotlin JS](https://kotlinlang.org/docs/reference/js-overview.html) |
| N/A | Not applicable. | It will be used when we have no idea what to write. |
| TBD | To be determined. | N/A |
| Black Cat, White Cat | A cat is good as long as it catches mice. The color of cat doesn't matter.| TBD. |
| Behavioral Polymorphism | The ability of an object to take on many forms based on its behaviors. | TBD. |
| Syntax Sugar | Having multiple ways to write code for same thing. | In Java, x = x + 3; and x += 3; are same ways to increment the variable x by 3. |
| Test Harness | An automated testing system | [JUnit](https://junit.org/) |

### 1.3 Intended Audience and Reading Suggestions

The audience of this document is programmers. <br>
Reading suggestions TBD.

### 1.4 Product Scope

The language supports object-orientation, static analysis, unit testing, CI, IDE, and transpiler.

### 1.5 References

TBD.

## 2. Overall Description

### 2.1 Product Perspective

We have following philosophies in the development of Infanino:

1. Black Cat, White Cat (黑猫白猫)

    It's the phrase used by [Deng Xiaoping](https://en.wikipedia.org/wiki/Deng_Xiaoping) to express his [pragmatism](https://en.wikipedia.org/wiki/Pragmatism). The actual quote is "不管白猫黑猫，能捉到老鼠就是好猫", which can be translated to "It doesn't matter if a cat is black or white, so long as it catches mice." This idea inspires us to create a concept of Behavioral Polymorphism.

1. Human Language

    We want to create a programming language that is close to human language as much as possible. In other words, we would avoid using special characters such as curly braces and semicolons.

1. Immunity

    We want to create a programming language that has an immune system. It should be able to catch anti-patterns and make sure it protects itself from bad codes.

1. Simplicity of Syntax

    It does not contain syntax sugar. It promotes the uniformity of coding style among programmers.

### 2.2 Product Functions

The main function of Infanino is to translate its code into another language. <br>
[See the sequence diagram about the translation process.](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBUAsYAcBOB7AxpAzt6aAzaYFAQwDttxTQ1zoD0BbaASXIIpHLWN+FIoA5pGDRq5IQFdSIgHQAoBaQzA0KaAAV0QskyaQUCpINAYQJ8mNYARAKLHTIc5bEBlAWegBBcqXAAngBehtiOKGYWFGKwOGIAEoLkOGEmEc5RVnBklEggUEYK2mi6pPqG0AC0AHxs9gBc0ADqKGAwGGgAJjDcbBxcPIrFpeUaADxjlZV1do0AYir5YDQwAO6twKCS0B3digo8wDBoAG4Vw3oGKPPcINjwO13cQkoXZVdVtbaz0B6mxDkqDQQHRFN9Pr9PM4fH5AiEUNhGgBhRAYADWxEQ0AAjjJwGAAtAUFIoNh9v4xAA1EHUWj0GyiSCqSCdBTgiZTSHAjAw-zBUKNOwodAaACyKVkkCKOkuFQ502+jRsdyQ1EJQpF0HFuElikOxzOGjeo0aAHFeAAjFQYtSYmAWyBCbjkZ6KSDkVnsybTP5eXx8+GI6DUtC0kH0AByaDEczQUg9+3BNTgcWgiRQyVwjQASvG7cQ4mTlOAxAAhdBo90p7BiJGkbA4aAMo7Mz32aDy6sJJIpQXC9RaiUiaUlWXjb0zJUqtXQDUD7XYSUHaMG84y96GM2W618fMOp3kF2SN0etntzuxGtpntZ6ALfIs3fdFtiC0VqtHK8Yes4RPt5OwICeQFI0gEUECRxgueE5gbkD7XNApruoYKyPN00C9AIwiiOIFDSLqI4jB8naKk206kIS2BSBgWC4NABg6vIQA)

### 2.3 User Classes and Characteristics

1. Programmer

    The main user of this product. They write code in Infanino language.

### 2.4 Operating Environment

The product should work on the following operating systems:
1. Windows
1. macOS
1. Linux

The specific versions TBD.

### 2.5 Design and Implementation Constraints

The source code of Infanino should satisfies the following conditions:

1. Zero complaints from all static analyzers.
1. All unit tests passed.
1. 90% or higher coverage rate.
1. Build success in CI servers.

### 2.6 User Documentation

[Infanino Github Wiki Page](https://github.com/pomeryt/Infanino/wiki)

### 2.7 Assumptions and Dependencies

The actual IDE may be developed in a separate repository.

## 3. External Interface Requirements

### 3.1 User Interfaces

1. Java 8+

### 3.2 Hardware Interfaces

1. Windows for development.
1. macOS for development.
1. Linux for CI.

### 3.3 Software Interfaces

1. JVM

    We use Java for development.

1. [Gradle](https://gradle.org/) as build tool.
1. [See Java libraries.](https://github.com/pomeryt/Infanino/blob/master/build.gradle)
1. Travis-CI

### 3.4 Communications Interfaces

All messages generated during the translation should be delivered to the IDE.

## 4. System Features

This section explains the key features of language.

### 4.1 Behavioral Polymorphism

* 4.1.1 Description and Priority

    * Due to the behavioral polymorphism, an object can be treated as another type of object if it has all the methods that another object has. This feature has highest priority.

* 4.1.2 Stimulus/Response Sequences

    The following sequence is an example of the behavioral polymorphism being used:

    1. A programmer defines a type 'A'. It has two methods: 'one' and 'two'.

    2. A programmer defines a type 'Z'. It has a method 'take' that accepts 'A' as a parameter.

    3. A programmer defines a type 'C'. It has three methods: 'one', 'two', and 'three'.

    4. A programmer can pass an object of 'C' into 'take' method as a parameter because 'C' contains all the methods (behaviors) of 'A'.

* 4.1.3 Functional Requirements

    * A type 'A' is said to be 'sufficient' to another type 'B' under following condition:
        'A' has all methods that 'B' has. A method in 'A' is regarded as the method in 'B' if the method name and number of parameters are same, and each corresponding parameter type, and return type are same or recursively sufficient.

    * A programmer can pass any object into a constructor or method as a parameter if the type of object is sufficient to the parameter type declared in the constructor or method.

### 4.2 Language Syntax

* 4.2.1 Description and Priority

    * The syntax details are written [here](https://github.com/pomeryt/Infanino/wiki/Basic-Syntax). The priority is high.

* 4.2.2 Stimulus/Response Sequences

    The syntax will be validated in the following sequence:

    1. A programmer starts compilation.
    1. The code will be validated from the validation rules.
    1. The code will be compiled if all validations has passed. Otherwise, it will fail to compile.

* 4.2.3 Functional Requirements

    * Syntax-checking is part of validations (along with the static analysis).
    
    * Spaces (code point: U+0020) are allowed for method names. Consecutive spaces are not allowed. 

    * Syntax sugar is not allowed.

### 4.3 Static Analysis

* 4.3.1 Description and Priority

    * Static analysis is a mandatory process in Infanino. It detects any anti-pattern in the code to maintain its quality. The priority is high.

* 4.3.2 Stimulus/Response Sequences

    The code will be inspected in the same sequence as 4.2.2.

* 4.3.3 Functional Requirements

    * The entire code should not be compiled if it does not pass the static analysis.

    * We will provide the specification on a separate document.

## 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements

If there are performance requirements for the product under various circumstances, state them
here and explain their rationale, to help the developers understand the intent and make suitable
design choices. Specify the timing relationships for real time systems. Make such requirements as
specific as possible. You may need to state performance requirements for individual functional
requirements or features.

### 5.2 Safety Requirements

Specify those requirements that are concerned with possible loss, damage, or harm that could
result from the use of the product. Define any safeguards or actions that must be taken, as well as
actions that must be prevented. Refer to any external policies or regulations that state safety
issues that affect the product’s design or use. Define any safety certifications that must be
satisfied.

### 5.3 Security Requirements

Specify any requirements regarding security or privacy issues surrounding use of the product or
protection of the data used or created by the product. Define any user identity authentication
requirements. Refer to any external policies or regulations containing security issues that affect the
product. Define any security or privacy certifications that must be satisfied.

### 5.4 Software Quality Attributes

Specify any additional quality characteristics for the product that will be important to either the
customers or the developers. Some to consider are: adaptability, availability, correctness,
flexibility, interoperability, maintainability, portability, reliability, reusability, robustness, testability,
and usability. Write these to be specific, quantitative, and verifiable when possible. At the least,
clarify the relative preferences for various attributes, such as ease of use over ease of learning.

### 5.5 Business Rules

List any operating principles about the product, such as which individuals or roles can perform
which functions under specific circumstances. These are not functional requirements in
themselves, but they may imply certain functional requirements to enforce the rules.

## 6. Other Requirements

Define any other requirements not covered elsewhere in the SRS. This might include database
requirements, internationalization requirements, legal requirements, reuse objectives for the
project, and so on. Add any new sections that are pertinent to the project.

## Appendix A: Glossary

Define all the terms necessary to properly interpret the SRS, including acronyms and
abbreviations. You may wish to build a separate glossary that spans multiple projects or the entire
organization, and just include terms specific to a single project in each SRS.

## Appendix B: Analysis Models

Optionally, include any pertinent analysis models, such as data flow diagrams, class diagrams,
state-transition diagrams, or entity-relationship diagrams.

## Appendix C: To Be Determined List

Collect a numbered list of the TBD (to be determined) references that remain in the SRS so they
can be tracked to closure.
