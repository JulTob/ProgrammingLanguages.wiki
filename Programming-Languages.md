
# Programming Languages

## Table of Contents

- [Compiled, Interpreted, or JIT-compiled](#compiled-interpreted-or-jit-compiled)
- [High or Low Level](#high-or-low-level)
- [Type System](#type-system)
  - [Type Strength: Strong or Weak](#type-strength-strong-or-weak)
  - [Type Expression: Manifest or Inferred](#type-expression-manifest-or-inferred)
  - [Type Checking: Static or Dynamic](#type-checking-static-or-dynamic)
  - [Type Safety: Safe or Unsafe](#type-safety-safe-or-unsafe)
- [Supported Paradigms](#supported-paradigms)
  - [Declarative](#declarative)
  - [Functional](#functional)
  - [Generic](#generic)
  - [Imperative](#imperative)
  - [Structured](#structured)
  - [Procedural](#procedural)
  - [Object-Oriented](#object-oriented)
- [Standardization](#standardization)
- [Imperative Paradigms](#imperative-paradigms)
  - [Procedural Programming Traditional](#procedural-programming-traditional)
  - [Object-Oriented Programming](#object-oriented-programming)
    - [Data Abstraction](#data-abstraction)
    - [Data Encapsulation](#data-encapsulation)
    - [Inheritance](#inheritance)
    - [Polymorphism](#polymorphism)
    - [Class](#class)
    - [Objects](#objects)
    - [Methods](#methods)
    - [Instances](#instances)
    - [Advantages](#advantages)
    - [Languages Differences](#languages-differences)
- [Layered and Modular Programming](#layered-and-modular-programming)
- [Declarative Paradigms](#declarative-paradigms)
  - [Functional](#functional-1)
  - [Logic](#logic)
  - [Mathematical](#mathematical)
- [Notation](#notation)
  - [Prefix](#prefix)
  - [Postfix](#postfix)
  - [Connectors](#connectors)
  - [Parenthesis Pyramid](#parenthesis-pyramid)
  - [Polish](#polish)
  - [Reverse Polish](#reverse-polish)
- [Value Attachment](#value-attachment)
  - [Define](#define)
  - [Assign](#assign)
- [Typification](#typification)
  - [Strong Types](#strong-types)
  - [Weak Types](#weak-types)

---

# Compiled, Interpreted, or JIT-compiled

**Compiled languages** are translated to the target machine's native language by a program called a compiler. This can result in very fast code, especially if the compiler is effective at optimizing, however the resulting code may not port well across operating systems and the compilation process may take a while.  
A **compiler** is a program that reads source code and produces a stand-alone executable program that can then be run.

**Interpreted languages** are read by a program called an interpreter and are executed by that program. While they are as portable as their interpreter and have no long compile times, interpreted languages are usually *much* slower than an equivalent compiled program.

Finally, **just-in-time compiled** (or JIT-compiled) languages are languages that are quickly compiled when programs written in them need to be run (usually with very little optimization), offering a balance between performance and portability.

---

# High or Low Level

Level refers to how much the language reflects the underlying system.  
The higher the level, the *less* similar it is to machine code.

- **Low-level languages** are close to machine code, suited for drivers or high-performance code. They are usually difficult to port and rarely interpreted.  
- **High-level languages** focus on human-friendly abstractions, easier to understand and develop in, but with less fine-grained control.

---

# Type System

A **type system** defines the rules for variable types in a language.  

## Type Strength: Strong or Weak

- **Strong typing** forbids nonsensical implicit casts (e.g., integer → Fruit).  
- **Weak typing** tries to coerce conversions automatically.

## Type Expression: Manifest or Inferred

- **Manifest typing** requires explicit type declarations.  
- **Inferred typing** deduces types from context.

## Type Checking: Static or Dynamic

- **Static typing** checks types before runtime.  
- **Dynamic typing** checks types at runtime.

## Type Safety: Safe or Unsafe

- **Safe languages** restrict operations that could cause undefined behavior.  
- **Unsafe languages** leave more responsibility to the programmer.

---

# Supported Paradigms

Programming paradigms are methodologies a language supports.

## Declarative

Focuses on *what* should be accomplished, not *how*.  

## Functional

Expresses problems as mathematical functions. Avoids states and mutable variables.  

## Generic

Defines algorithms in terms of unspecified types, filled in later.  

## Imperative

Gives ordered instructions to the computer. Opposite of declarative.  

## Structured

Provides structured control flow (if/else, loops). Deprecates arbitrary jumps.  

## Procedural

Focuses on procedures/subroutines. A subset of imperative programming.  

## Object-Oriented

Models problems in terms of objects. Encourages reuse and clarity.  

---

# Standardization

Some languages are standardized (ANSI, ISO), others follow de facto standards. Standardization ensures portability across compilers and interpreters.

---

# Imperative Paradigms

Instructional style programming.

## Procedural Programming Traditional

Data and functions are separate.

## Object-Oriented Programming

Key concepts:

### Data Abstraction

Classes to describe “Objects”.

### Data Encapsulation

Restrict access to data and methods.  

### Inheritance

Derived classes extend base classes.  

### Polymorphism

One instruction may have multiple behaviors.  

### Class

Defines the structure and behavior of objects.  
Also a module containing members.  

### Objects

Instances of classes, combining data and methods.  

### Methods

Custom processes defined in classes.  

### Instances

Specific realizations of classes.  

### Advantages

- Access Control  
- Portability  
- Self-Contained  

### Languages Differences

1. If a type defines both data and methods → conceptually a class (C++, Java).  
2. If a class combines interface and implementation (Java), vs separation (C++, Ada).

---

# Layered and Modular Programming

Programs are subdivided into modules and layers of abstraction.  
- Group related functionality.  
- Use clear names.  
- Hide implementation details.  
- Communicate only through defined interfaces.  

This layered style underpins modern software engineering.

---

# Declarative Paradigms

Programmer declares properties of the result.  

## Functional

Result = value of functions.  

## Logic

Result = answer to a query.  

## Mathematical

Result = solution to an optimization problem.  

---

# Notation

Different grammar/notation styles in languages:

## Prefix

```text
Σ 2 4 12 29   →   Add(2,4,12,29) → 2+4+12+29
````

## Postfix

```text
3 !   →   Factorial(3) → 3·2·1
```

## Connectors

```text
3 + 5   →   Add(3,5)
```

## Parenthesis Pyramid

```text
((3 + 5) / (2 * (1+3)))   →   order defined by nesting
```

## Polish

```text
/ + 3 5 * 2 + 3 1
```

## Reverse Polish

```text
1 3 + 2 * 3 5 + /
```

---

# Value Attachment

How variables get values.

## Define

Variable comes first.

```text
x := 3 + 2
x = 3 + 2
```

## Assign

Variable comes last.

```text
3 + 2 => x
3 + 2 = x
```

---

# Typification

Types define valid values of variables.

## Strong Types

Types don’t mix implicitly.

## Weak Types

Types can be mixed or coerced.

