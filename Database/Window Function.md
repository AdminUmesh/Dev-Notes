# Window Function
**Window Function** performs a calculation on multiple rows related to the current row.

`Unlike GROUP BY, it **does not collapse rows**.`

---

## Basic Syntax
```sql
FUNCTION_NAME() OVER (
    PARTITION BY column
    ORDER BY column
)
```

### Most Important Part
```sql
OVER(...)
```

`OVER()` defines the rows on which the window function performs its calculation.

---

# 1. ROW_NUMBER()

`ROW_NUMBER()` assigns a **unique sequential number** to each row.

### Example

```sql
SELECT
    StudentName,
    Marks,
    ROW_NUMBER() OVER (
        ORDER BY Marks DESC
    ) AS RowNum
FROM Students;
```

### Result

| StudentName | Marks | RowNum |
| ----------- | ----: | -----: |
| Simran      |    90 |      1 |
| Rahul       |    70 |      2 |
| Karan       |    70 |      3 |
| Karan       |    60 |      4 |

### Important

Even if two students have the same marks, `ROW_NUMBER()` gives them **different numbers**.

---

# 2. RANK()

`RANK()` assigns the **same rank to rows with the same value**.

If there is a tie, the next rank is skipped.

### Example

```sql
SELECT
    StudentName,
    Marks,
    RANK() OVER (
        ORDER BY Marks DESC
    ) AS RankNum
FROM Students;
```

### Result

| StudentName | Marks | RankNum |
| ----------- | ----: | ------: |
| Simran      |    90 |       1 |
| Rahul       |    70 |       2 |
| Karan       |    70 |       2 |
| Amit        |    60 |       4 |

Notice that there is **no rank 3** because Rahul and Karan both have rank 2.

---

# 3. DENSE_RANK()

`DENSE_RANK()` also gives the **same rank to rows with the same value**, but it **does not skip the next rank**.

### Example

```sql
SELECT
    StudentName,
    Marks,
    DENSE_RANK() OVER (
        ORDER BY Marks DESC
    ) AS RankNum
FROM Students;
```

### Result

| StudentName | Marks | RankNum |
| ----------- | ----: | ------: |
| Simran      |    90 |       1 |
| Rahul       |    70 |       2 |
| Karan       |    70 |       2 |
| Amit        |    60 |       3 |

---

### Easy way to remember

* **ROW_NUMBER** → Always unique number
* **RANK** → Same rank for ties, **skips** rank
* **DENSE_RANK** → Same rank for ties, **doesn't skip** rank

---

# 6. PARTITION BY

`PARTITION BY` divides the rows into groups, and the window function works **separately inside each group**.

### Example

Suppose we have:

| Department | Name   | Salary |
| ---------- | ------ | -----: |
| IT         | Rahul  |  80000 |
| IT         | Amit   |  60000 |
| HR         | Simran |  70000 |
| HR         | Priya  |  50000 |

```sql
SELECT
    Department,
    Name,
    Salary,
    ROW_NUMBER() OVER (
        PARTITION BY Department
        ORDER BY Salary DESC
    ) AS DeptRank
FROM Employees;
```

### Result

| Department | Name   | Salary | DeptRank |
| ---------- | ------ | -----: | -------: |
| IT         | Rahul  |  80000 |        1 |
| IT         | Amit   |  60000 |        2 |
| HR         | Simran |  70000 |        1 |
| HR         | Priya  |  50000 |        2 |

Here, ranking **starts again from 1 for each department**.

---

# GROUP BY Vs Window Function

Unlike GROUP BY, Window function **does not collapse rows**.

## 1. Employee Table

Suppose we have this `Employees` table:

| Employee | Department | Salary |
|---|---|---:|
| Rahul | IT | 30000 |
| Amit | IT | 40000 |
| Priya | HR | 25000 |
| Neha | HR | 35000 |

## 2. Using `GROUP BY`

**Requirement:** Find the total salary of each department.

```sql
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY Department;
```

**Output:**

| Department | TotalSalary |
|---|---:|
| IT | 70000 |
| HR | 60000 |

**What happens?**
- The result contains one row per department.
- Individual employee rows are not shown in this result.

## 3. Using a Window Function

**Requirement:** Show each employee's salary along with their department's total salary.

```sql
SELECT
    Employee,
    Department,
    Salary,
    SUM(Salary) OVER (PARTITION BY Department) AS TotalSalary
FROM Employees;
```

**Output:**

| Employee | Department | Salary | TotalSalary |
|---|---|---:|---:|
| Rahul | IT | 30000 | 70000 |
| Amit | IT | 40000 | 70000 |
| Priya | HR | 25000 | 60000 |
| Neha | HR | 35000 | 60000 |

**What happens?**

- The IT department total is calculated as 70000.
- The HR department total is calculated as 60000.
- Each employee's individual row remains in the result.
- The department total is repeated for each employee in that department.

## 4. Easy Way to Remember

- **GROUP BY = Combine rows into groups and return a summary.**
- **Window Function = Calculate across rows but keep individual rows.**
