# 🗂️ HR Database ER Diagram

Exact relational schema built from `Data/hr_*.sql` (**7 tables**, including `job_history` and the `employees` → `manager_id` self-reference):

```mermaid
erDiagram
    regions ||--o{ countries : contains
    countries ||--o{ locations : locates
    locations ||--o{ departments : hosts
    departments ||--o{ employees : employs
    jobs ||--o{ employees : assigns
    employees ||--o{ employees : manages
    employees ||--o{ departments : "manages (optional)"
    employees ||--o{ job_history : records
    jobs ||--o{ job_history : "past role"
    departments ||--o{ job_history : "past dept"

    regions {
        int region_id PK
        varchar region_name
    }
    countries {
        char country_id PK
        varchar country_name
        int region_id FK
    }
    locations {
        int location_id PK
        varchar street_address
        varchar postal_code
        varchar city
        varchar state_province
        char country_id FK
    }
    departments {
        int department_id PK
        varchar department_name
        int manager_id FK
        int location_id FK
    }
    jobs {
        varchar job_id PK
        varchar job_title
        decimal min_salary
        decimal max_salary
    }
    employees {
        int employee_id PK
        varchar first_name
        varchar last_name
        varchar email
        varchar phone_number
        date hire_date
        varchar job_id FK
        decimal salary
        decimal commission_pct
        int manager_id FK
        int department_id FK
    }
    job_history {
        int employee_id PK, FK
        date start_date PK
        date end_date
        varchar job_id FK
        int department_id FK
    }
```

<sub><code>job_history</code> enforces a composite unique key on <code>(employee_id, start_date)</code>.</sub>

---

## Original MySQL Workbench screenshot

![Screenshot 2025-01-12 134316](https://github.com/user-attachments/assets/1ed89c63-1067-4d61-b47e-80d179ec6698)
