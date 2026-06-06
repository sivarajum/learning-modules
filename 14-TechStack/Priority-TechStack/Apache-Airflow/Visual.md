# Apache Airflow - Visual Learning Guide

## 🎨 Visual Learning: DAG Flows, Task Dependencies, Execution

---

## 📊 Airflow Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Scheduler"
        A[DAG Parser]
        B[Task Scheduler]
    end
    
    subgraph "Executor"
        C[Local Executor]
        D[Celery Executor]
        E[K8s Executor]
    end
    
    subgraph "Metadata DB"
        F[PostgreSQL/MySQL]
    end
    
    subgraph "Workers"
        G[Worker 1]
        H[Worker 2]
        I[Worker N]
    end
    
    A --> B
    B --> C
    B --> D
    B --> E
    C --> G
    D --> G
    D --> H
    E --> I
    B --> F
    G --> F
    H --> F
    I --> F
    
    style A fill:#4285f4
    style B fill:#34a853
    style F fill:#ea4335
```

---

## 🔄 DAG Execution Flow

### Simple DAG Flow

```mermaid
flowchart LR
    A[Extract] --> B[Transform]
    B --> C[Load]
    
    style A fill:#4285f4
    style B fill:#34a853
    style C fill:#ea4335
```

### Parallel DAG Flow

```mermaid
graph TB
    A[Extract A] --> C[Transform]
    B[Extract B] --> C
    C --> D[Load]
    
    style A fill:#4285f4
    style B fill:#4285f4
    style C fill:#34a853
    style D fill:#ea4335
```

### Conditional DAG Flow

```mermaid
flowchart TD
    A[Extract] --> B{Check Condition}
    B -->|True| C[Process A]
    B -->|False| D[Process B]
    C --> E[Load]
    D --> E
    
    style B fill:#fbbc04
    style E fill:#ea4335
```

---

## 🎯 Key Visual Takeaways

1. **DAG = Workflow Graph**
2. **Tasks = Nodes**
3. **Dependencies = Edges**
4. **Scheduler = Orchestrator**
5. **Executor = Task Runner**

---

## 📚 Next Steps

1. ✅ Review these diagrams
2. 🏗️ Draw them yourself
3. 💬 Use in interviews
4. 🔗 Connect to your projects

---

**Visual learning helps!** Use these to explain Airflow in interviews.

