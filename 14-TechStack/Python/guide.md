# Python Technology Guide

## Table of Contents

1. [Introduction](#introduction)
2. [Syntax and Semantics](#syntax-and-semantics)
3. [Data Types](#data-types)
4. [Control Structures](#control-structures)
5. [Functions](#functions)
6. [Object-Oriented Programming](#object-oriented-programming)
7. [Modules and Packages](#modules-and-packages)
8. [Error Handling](#error-handling)

## Introduction

Python is a high-level, interpreted programming language known for its simplicity and readability.

```mermaid
graph LR
A[Python Code] --> B[Interpreter]
B --> C[Execution]
```

## Syntax and Semantics

- Indentation for blocks
- Statements: assignment, expression, control
- Dynamic typing

```mermaid
graph TD
A[Syntax] --> B[Indentation]
A --> C[Statements]
A --> D[Expressions]
B --> E[Block Definition]
C --> F[Assignment]
C --> G[Control Flow]
D --> H[Arithmetic]
D --> I[Function Calls]
```

## Data Types

- Primitive: int, float, str, bool
- Collections: list, tuple, dict, set

```mermaid
graph TD
A[Data Types] --> B[Primitive]
A --> C[Collections]
B --> D[int]
B --> E[float]
B --> F[str]
B --> G[bool]
C --> H[list]
C --> I[tuple]
C --> J[dict]
C --> K[set]
```

## Control Structures

- Conditional: if, elif, else
- Loops: for, while
- Exception: try, except

```mermaid
graph TD
A[Control Structures] --> B[Conditional]
A --> C[Loops]
A --> D[Exception Handling]
B --> E[if]
B --> F[elif]
B --> G[else]
C --> H[for]
C --> I[while]
D --> J[try]
D --> K[except]
D --> L[finally]
```

## Functions

- Defined with def
- Parameters and return values
- Lambda functions

```mermaid
graph TD
A[Functions] --> B[Definition]
A --> C[Parameters]
A --> D[Return]
A --> E[Lambda]
B --> F[def keyword]
C --> G[Positional]
C --> H[Keyword]
D --> I[Value]
D --> J[None]
E --> K[Anonymous]
```

## Object-Oriented Programming

- Classes and objects
- Inheritance, polymorphism
- Methods and attributes

```mermaid
graph TD
A[OOP] --> B[Classes]
A --> C[Objects]
A --> D[Inheritance]
A --> E[Polymorphism]
B --> F[Attributes]
B --> G[Methods]
C --> H[Instantiation]
D --> I[Base Class]
D --> J[Derived Class]
E --> K[Method Overriding]
```

## Modules and Packages

- Importing code
- Standard library
- Third-party packages

```mermaid
graph TD
A[Modules] --> B[Import]
A --> C[Standard Library]
A --> D[Third-Party]
B --> E[from ... import]
B --> F[import ...]
C --> G[os]
C --> H[sys]
D --> I[numpy]
D --> J[pandas]
```

## Error Handling

- Exceptions
- Try-except blocks
- Raising exceptions

```mermaid
graph TD
A[Error Handling] --> B[Exceptions]
A --> C[Try-Except]
A --> D[Raise]
B --> E[Built-in]
B --> F[Custom]
C --> G[try]
C --> H[except]
C --> I[else]
C --> J[finally]
D --> K[raise keyword]</content>
<parameter name="filePath">/Users/sivarajumalladi/Documents/GitHub/LearningBot/14-TechStack/AI-ML/guide.md
