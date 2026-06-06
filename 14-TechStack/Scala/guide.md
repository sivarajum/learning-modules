# Scala Guide

## Table of Contents
- [Introduction](#introduction)
- [History](#history)
- [Platforms and License](#platforms-and-license)
- [Examples](#examples)
- [Features](#features)
- [Concurrency](#concurrency)
- [Cluster Computing](#cluster-computing)
- [Testing](#testing)
- [Versions](#versions)
- [Adoption](#adoption)

## Introduction
Scala is a multi-paradigm programming language combining object-oriented and functional programming. Designed to be concise, it runs on JVM, JavaScript, and native.

```mermaid
graph TD
    A[Scala] --> B[Object-Oriented]
    A --> C[Functional]
    A --> D[Concise Syntax]
    D --> E[Runs on JVM/JS/Native]
```

## History
Designed by Martin Odersky in 2001 at EPFL. Public release in 2004. Typesafe Inc. founded in 2011.

```mermaid
timeline
    title History of Scala
    2001 : Design started at EPFL
    2004 : Public release
    2011 : Typesafe Inc. founded
```

## Platforms and License
Runs on JVM, compatible with Java. Scala.js for JavaScript, Scala Native for LLVM. Apache 2.0 license.

```mermaid
flowchart LR
    A[Scala] --> B[JVM]
    A --> C[JavaScript via Scala.js]
    A --> D[Native via Scala Native]
    B --> E[Java Interop]
```

## Examples
Hello World: @main def main() = println("Hello, World!"). Classes with parameters, pattern matching, for-expressions.

```mermaid
stateDiagram-v2
    [*] --> Hello World
    Hello World --> Classes
    Classes --> Pattern Matching
    Pattern Matching --> For-expressions
    For-expressions --> [*]
```

## Features
Syntactic flexibility, unified type system, functional tendencies (immutability, lazy evaluation, tail recursion, case classes), object-oriented extensions (traits, mixins), expressive type system, type enrichment.

```mermaid
mindmap
  root((Features))
    ::icon(fa fa-code)
    Syntactic Flexibility
    Unified Type System
    Functional Tendencies
      Immutability
      Lazy Evaluation
      Tail Recursion
      Case Classes
    Object-Oriented Extensions
      Traits
      Mixins
    Expressive Type System
    Type Enrichment
```

## Concurrency
Futures and promises, actors (Akka), data parallelism, STM.

```mermaid
graph TD
    A[Concurrency] --> B[Futures/Promises]
    A --> C[Actors]
    A --> D[Data Parallelism]
    A --> E[STM]
```

## Cluster Computing
Apache Spark written in Scala.

```mermaid
flowchart LR
    A[Scala] --> B[Apache Spark]
    B --> C[Big Data Processing]
```

## Testing
ScalaTest, ScalaCheck, specs2, ScalaMock, JUnit, TestNG.

```mermaid
pie title Testing Frameworks
    "ScalaTest" : 25
    "ScalaCheck" : 20
    "specs2" : 20
    "ScalaMock" : 15
    "JUnit/TestNG" : 20
```

## Versions
From 1.0 in 2004 to 3.7.4 in 2025. Major versions: 2.x stable, 3.x with new syntax.

```mermaid
timeline
    title Scala Versions
    2004 : 1.0
    2006 : 2.0
    2011 : 2.9
    2019 : 2.13
    2021 : 3.0
```

## Adoption
Used by Twitter, Tesla, Apache Kafka, Gilt, Foursquare, Coursera, Apple, Guardian, NYT, etc.

```mermaid
mindmap
  root((Adoption))
    ::icon(fa fa-users)
    Twitter
    Tesla
    Apache Kafka
    Gilt
    Foursquare
    Coursera
    Apple
    Guardian
    NYT
    Walmart Canada
    Duolingo
    HMRC
    M1 Finance
```
