# Real-Time Processing Guide

## Table of Contents
- [Introduction](#introduction)
- [Criteria](#criteria)
- [History](#history)
- [Real-Time and High-Performance](#real-time-and-high-performance)
- [Near Real-Time](#near-real-time)
- [Design Methods](#design-methods)

## Introduction
Real-time computing (RTC) involves hardware and software systems subject to real-time constraints, guaranteeing response within specified deadlines. It controls environments by receiving, processing, and returning results quickly.

```mermaid
graph TD
    A[Event] --> B[Real-Time System]
    B --> C[Process Data]
    C --> D[Response within Deadline]
    D --> E[Environment Control]
```

## Criteria
Hard: Missing deadline is total failure. Firm: Infrequent misses tolerable. Soft: Usefulness degrades after deadline. In DSP: Processing delay bounded, mean time per sample ≤ sampling period.

```mermaid
pie title Real-Time Criteria
    "Hard" : 33
    "Firm" : 33
    "Soft" : 34
```

## History
Derived from simulation matching real process rate. Analog computers simulated faster than real-time. Minicomputers in embedded systems increased need for low-latency responses. RTOS with background-foreground scheduling.

```mermaid
timeline
    title History of Real-Time Computing
    1950s : Analog computers for simulation
    1970s : Minicomputers, embedded systems
    1980s : RTOS, background-foreground scheduling
    1990s : Real-time Java, microprocessors
```

## Real-Time and High-Performance
Real-time is not high-performance. Real-time ensures consistent output within deadlines, not high throughput. High-performance is amount of processing in given time.

```mermaid
flowchart LR
    A[Real-Time] --> B[Consistent Output]
    B --> C[Within Deadlines]
    D[High-Performance] --> E[Processing Amount]
    E --> F[In Given Time]
```

## Near Real-Time
Refers to delay in automated data processing or network transmission. Allows playing video/images approximately real-time without waiting for full file download. Incompatible databases sync/share data in near real-time.

```mermaid
stateDiagram-v2
    [*] --> Event
    Event --> Processing
    Processing --> Transmission
    Transmission --> Use
    Use --> [*]
    note right of Transmission : Near Real-Time Delay
```

## Design Methods
MASCOT, HOOD, Real-Time UML, AADL, Ravenscar profile, Real-time Java. Provide frameworks for building real-time applications.

```mermaid
mindmap
  root((Design Methods))
    ::icon(fa fa-cogs)
    MASCOT
    HOOD
    Real-Time UML
    AADL
    Ravenscar Profile
    Real-Time Java
```
