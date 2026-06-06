# Apache Airflow - Interview Questions (Basic to Advanced)

## 🎯 Interview Preparation Guide

Practice these questions to ace your Airflow interviews. Critical for data pipeline orchestration.

---

## 🟢 BASIC LEVEL Questions

### Q1: What is Apache Airflow?

**Answer:**
"Apache Airflow is an open-source platform for programmatically authoring, scheduling, and monitoring workflows. It's the most popular workflow orchestration tool for data pipelines.

I use Airflow because:

1. **Workflow Orchestration**: Define complex DAGs
2. **Scheduling**: Cron-like scheduling
3. **Monitoring**: Built-in UI
4. **Extensible**: Rich ecosystem
5. **Industry Standard**: Most common tool

I use Airflow to orchestrate ETL pipelines, scheduling daily data processing jobs with dependencies and monitoring."

**Key Points:**
- Workflow orchestration
- DAG-based
- Scheduling
- Monitoring

---

### Q2: What is a DAG?

**Answer:**
"DAG stands for Directed Acyclic Graph. It's a workflow definition in Airflow.

**Properties:**
- **Directed**: Tasks have dependencies (arrows)
- **Acyclic**: No cycles (can't loop back)
- **Graph**: Network of tasks

**Example:**
```python
extract >> transform >> load
```

**Benefits:**
- Visual representation
- Dependency management
- Parallel execution
- Error handling

I define DAGs to represent data pipelines, with tasks for extract, transform, and load operations."

**Key Points:**
- Directed Acyclic Graph
- Task dependencies
- No cycles
- Workflow definition

---

### Q3: What are operators in Airflow?

**Answer:**
"Operators define what a task does:

**Common Operators:**
- **PythonOperator**: Run Python functions
- **BashOperator**: Run bash commands
- **SQLOperator**: Run SQL queries
- **Sensor**: Wait for conditions

**Example:**
```python
extract = PythonOperator(
    task_id='extract',
    python_callable=extract_function
)
```

**Benefits:**
- Reusable components
- Type-specific operations
- Easy to extend

I use PythonOperator for data processing, BashOperator for file operations, and Sensors for waiting on external conditions."

**Key Points:**
- Define task behavior
- Type-specific
- Reusable
- Extensible

---

## 🟡 INTERMEDIATE LEVEL Questions

### Q4: How do you handle task dependencies?

**Answer:**
"**Dependency Operators:**
- `>>`: Set downstream dependency
- `<<`: Set upstream dependency
- `[task1, task2] >> task3`: Multiple upstream

**Example:**
```python
# Sequential
extract >> transform >> load

# Parallel
[extract_a, extract_b] >> transform

# Complex
extract >> [transform_a, transform_b] >> load
```

**Best Practices:**
- Clear dependencies
- Avoid cycles
- Use task groups for organization
- Document dependencies

I use dependency operators to define clear task execution order, enabling parallel processing where possible."

**Key Points:**
- `>>` and `<<` operators
- Multiple dependencies
- Parallel execution
- Clear structure

---

### Q5: How do you handle errors and retries?

**Answer:**
"**Error Handling:**

**1. Retries**
```python
default_args = {
    'retries': 3,
    'retry_delay': timedelta(minutes=5)
}
```

**2. Task-Level Retries**
```python
task = PythonOperator(
    task_id='task',
    retries=3,
    retry_delay=timedelta(minutes=5)
)
```

**3. Exception Handling**
```python
def task_function(**context):
    try:
        # Task logic
        pass
    except Exception as e:
        # Handle error
        raise
```

**4. On Failure Callbacks**
```python
def on_failure_callback(context):
    # Send alert, log error
    pass

task = PythonOperator(
    task_id='task',
    on_failure_callback=on_failure_callback
)
```

I implement retries, error handling, and callbacks to ensure robust pipeline execution."

**Key Points:**
- Retry configuration
- Exception handling
- Callbacks
- Monitoring

---

## 🔴 ADVANCED LEVEL Questions

### Q6: How do you design scalable Airflow architecture?

**Answer:**
"**Architecture Components:**

**1. Executor Choice**
- **LocalExecutor**: Single machine
- **CeleryExecutor**: Distributed, scalable
- **K8sExecutor**: Kubernetes-native

**2. Worker Scaling**
- Scale workers based on load
- Auto-scaling with K8s
- Resource allocation

**3. Database**
- PostgreSQL/MySQL for metadata
- Connection pooling
- Backup strategy

**4. Monitoring**
- Airflow UI
- External monitoring (Prometheus)
- Alerting

**5. DAG Organization**
- Modular DAGs
- Shared code
- Version control

**Best Practices:**
- Use Celery/K8s executor for scale
- Monitor worker utilization
- Optimize DAG structure
- Use task pools for resource management

I design scalable architecture with Celery executor, multiple workers, and proper monitoring."

**Key Points:**
- Executor choice
- Worker scaling
- Database optimization
- Monitoring

---

## 🎯 Key Takeaways

1. **Airflow = Orchestration**
2. **DAG = Workflow**
3. **Tasks = Work Units**
4. **Operators = Task Types**
5. **Dependencies = Execution Order**

---

## ✅ Practice Checklist

- [ ] Can explain Airflow in 2 minutes
- [ ] Understand DAGs
- [ ] Know operators
- [ ] Understand dependencies
- [ ] Know error handling
- [ ] Ready for system design questions

---

**Remember**: Airflow is critical for pipeline orchestration!

