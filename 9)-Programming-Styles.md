## Programming Styles

## Programming Styles

# 

# Imperative Paradigms

Instructional.

## Procedural Programing Traditional

Data and functions are kept separated.

## Object Oriented Programing

The main concepts of Object Orientation are:

#### Data Abstraction.

Classes to Describe “Objects”.

#### Data Encapsulation.

Controlled Access to Object’s data. The Programmer has the ability to restrict access to the Type’s functions and Data (It’s members),

#### Inheritance

Derived Classes.

#### Polymorphism

Instructions that can have multiple effects during program execution.

### Class

Is a ***Data Type***. The Type **Objects** belong to. Specifies the *Fields* and the *Operations* that may be invoked on any Object.

Is also a Module. For that reason,  Fields and Operations are also called ***Members**.* 

A Class is a custom Type described by the programer.

### Objects

Combine Data (properties) and functions (capacities). A class defines an Object Type by defining both.

It’s the specific “variable” for the Class (*type*) 

Objects communicate by sending messages, which activate another object’s capacities.

An object is a variable of a class type.

### Methods

Methods are custom processes for the class type.

### Instances

Each of the sub-variables that conform an Object.

### Advantages

Access Control.

Transportability.

Self Contained. Self Controlled.

### Languages differences

#### 1\.

If a type also defines a Modulus, in a single feature that’s conceptually a class. C++ and derivations, like Java.

Explicit Modulation. Like Ada, CLOS, Smalltalk.

#### 2\.

If a Class combines logical interface and implementation together. Like Java.

Separates abstraction and implementation. C++ and Ada.

## Layered and Modular Programming

The Programs are subdivided in Moduli. Little sections of the source code, in different files, that are classified per abstract category.  These levels of abstraction build on other, creating layers of abstraction.

Self made Types and their processes should go together. That goes for Classes too.

Similar functionalities should go together.

Modulate as much as possible. When in doubt, subdivide.

Programs should not do anything not self evident. Processes should be well defined with names that make them obvious. Variables should have clear names that clarify what they are, and types should end with “**\_type**”, ”**\_class**”, or any equivalent aclaration. 

Any obscurity should be avoided when writing code. Source code is a tool for the **Humans** to understand, not for the computer. 

All implementations should be hidden.

Work in layers of abstraction. Layers communicate, but don’t ever mix.

It can be argued that a good implementation should make traditional OOP obsolete, but builds on it. 

This style is not only recommended, but is the basis of all Computer Technology.

#  

# Declarative Paradigms

The programmer declares properties of the desired result.

## Functional

The desired result is declared as the value of a series of function applications.

## Logic

The result is the answer to a question.

## Mathematical

Solution to a problem (Optimization)