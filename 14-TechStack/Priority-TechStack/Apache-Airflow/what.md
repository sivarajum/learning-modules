# Apache Airflow - Complete Guide (Basic to Advanced)

## 🎯 What is Apache Airflow?

**Apache Airflow** is an open-source platform for programmatically authoring, scheduling, and monitoring workflows. Critical for data pipeline orchestration.

### Why Airflow?
- **Workflow Orchestration**: Define complex DAGs
- **Scheduling**: Cron-like scheduling
- **Monitoring**: Built-in UI
- **Extensible**: Rich ecosystem
- **Industry Standard**: Most common orchestration tool

---

## 📚 Learning Path: Basic → Intermediate → Advanced

---

## 🟢 LEVEL 1: BASIC (Getting Started)

### Basic DAG

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'data_team',
    'depends_on_past': False,
    'start_date': datetime(2024, 1, 1),
    'retries': 1,
    'retry_delay': timedelta(minutes=5)
}

dag = DAG(
    'etl_pipeline',
    default_args=default_args,
    description='Simple ETL pipeline',
    schedule_interval=timedelta(days=1)
)

def extract():
    print("Extracting data...")

def transform():
    print("Transforming data...")

def load():
    print("Loading data...")

extract_task = PythonOperator(
    task_id='extract',
    python_callable=extract,
    dag=dag
)

transform_task = PythonOperator(
    task_id='transform',
    python_callable=transform,
    dag=dag
)

load_task = PythonOperator(
    task_id='load',
    python_callable=load,
    dag=dag
)

extract_task >> transform_task >> load_task
```

### Key Concepts

#### 1. **DAG (Directed Acyclic Graph)**
- Workflow definition
- Tasks and dependencies
- No cycles

#### 2. **Tasks**
- Individual work units
- Operators define task type
- Can have dependencies

#### 3. **Operators**
- PythonOperator: Run Python functions
- BashOperator: Run bash commands
- SQLOperator: Run SQL queries

#### 4. **Scheduling**
- Cron expressions
- Timedelta
- Trigger-based

---

## 🟡 LEVEL 2: INTERMEDIATE (Production Patterns)

### Complex DAG with Dependencies

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator

dag = DAG('complex_pipeline', default_args=default_args)

# Parallel tasks
extract_a = PythonOperator(task_id='extract_a', python_callable=extract_a, dag=dag)
extract_b = PythonOperator(task_id='extract_b', python_callable=extract_b, dag=dag)

# Join
transform = PythonOperator(task_id='transform', python_callable=transform, dag=dag)

# Dependencies
[extract_a, extract_b] >> transform
```

### XComs (Cross-Communication)

```python
def push_data(**context):
    return {'key': 'value'}

def pull_data(**context):
    data = context['ti'].xcom_pull(task_ids='push_task')
    print(data)

push_task = PythonOperator(
    task_id='push_task',
    python_callable=push_data,
    dag=dag
)

pull_task = PythonOperator(
    task_id='pull_task',
    python_callable=pull_data,
    dag=dag
)

push_task >> pull_task
```

### Sensors

```python
from airflow.sensors.filesystem import FileSensor

file_sensor = FileSensor(
    task_id='wait_for_file',
    filepath='/data/input.csv',
    poke_interval=60,
    timeout=3600,
    dag=dag
)
```

---

## 🔴 LEVEL 3: ADVANCED (Production Excellence)

### Dynamic DAGs

```python
def create_dag(dag_id, schedule, default_args):
    dag = DAG(dag_id, schedule_interval=schedule, default_args=default_args)
    
    with dag:
        extract = PythonOperator(task_id='extract', python_callable=extract)
        transform = PythonOperator(task_id='transform', python_callable=transform)
        extract >> transform
    
    return dag

# Create multiple DAGs
for i in range(10):
    dag_id = f'dynamic_dag_{i}'
    globals()[dag_id] = create_dag(dag_id, '@daily', default_args)
```

### Task Groups

```python
from airflow.utils.task_group import TaskGroup

with TaskGroup("etl_group") as etl_group:
    extract = PythonOperator(task_id='extract', python_callable=extract)
    transform = PythonOperator(task_id='transform', python_callable=transform)
    load = PythonOperator(task_id='load', python_callable=load)
    extract >> transform >> load
```

### Custom Operators

```python
from airflow.models import BaseOperator

class CustomOperator(BaseOperator):
    def __init__(self, param, **kwargs):
        super().__init__(**kwargs)
        self.param = param
    
    def execute(self, context):
        # Custom logic
        return self.param
```

---

## 🏗️ Architecture Patterns

### Pattern 1: Simple Pipeline
```
Extract → Transform → Load
```

### Pattern 2: Parallel Processing
```
Extract A ──┐
            ├→ Transform → Load
Extract B ──┘
```

### Pattern 3: Conditional
```
Extract → Check → [If True: Process A, If False: Process B] → Load
```

---

## 📊 Best Practices

### 1. **Idempotency**
- Tasks should be idempotent
- Can rerun safely
- Handle failures gracefully

### 2. **Task Size**
- Keep tasks focused
- One task = one operation
- Easier to debug

### 3. **Error Handling**
- Set retries
- Use retry_delay
- Handle exceptions

### 4. **Monitoring**
- Use Airflow UI
- Set up alerts
- Monitor task duration

---

## 🎯 Key Takeaways

1. **Airflow = Workflow Orchestration**
2. **DAG = Workflow Definition**
3. **Tasks = Work Units**
4. **Operators = Task Types**
5. **Scheduling = Automation**

---

## 📚 Next Steps

1. ✅ Read this guide
2. 📊 Review `Visual.md` for flows
3. 💬 Practice `Interview.md` questions
4. 🏗️ Build pipelines
5. 🎯 Explain it confidently

