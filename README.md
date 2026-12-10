The easiest way to understand SQL joins is to ask: **Which rows do I want to retain when there is no match between two tables?**

Assume these two tables:

**Employees**

| emp_id | name | dept_id |
| ------ | ---- | ------- |
| 1      | A    | 10      |
| 2      | B    | 20      |
| 3      | C    | 30      |

**Departments**

| dept_id | dept_name   |
| ------- | ----------- |
| 10      | Engineering |
| 20      | Sales       |
| 40      | HR          |

### **1. INNER JOIN**

**Use it when you only want records that have a match in both tables.**

Example: Find employees who belong to an existing department; employee C is excluded because department 30 does not exist.

```
SELECT e.name, d.dept_name
FROM Employees e
INNER JOIN Departments d
    ON e.dept_id = d.dept_id;
```

### **2. LEFT JOIN (LEFT OUTER JOIN)**

**Use it when you want every record from the left table, even when there is no matching record in the right table.**

Example: Find every employee and their department, including employee C, whose department will appear as `NULL`.

```
SELECT e.name, d.dept_name
FROM Employees e
LEFT JOIN Departments d
    ON e.dept_id = d.dept_id;
```

### **3. RIGHT JOIN (RIGHT OUTER JOIN)**

**Use it when you want every record from the right table, even when there is no matching record in the left table.**

Example: Find every department and its employees, including HR, which has no employees.

```
SELECT e.name, d.dept_name
FROM Employees e
RIGHT JOIN Departments d
    ON e.dept_id = d.dept_id;
```

### **4. FULL OUTER JOIN**

**Use it when you want all records from both tables, whether they match or not.**

Example: Get every employee and every department, including employee C (no matching department) and HR (no matching employee).

```
SELECT e.name, d.dept_name
FROM Employees e
FULL OUTER JOIN Departments d
    ON e.dept_id = d.dept_id;
```

### **5. CROSS JOIN**

**Use it when you want every possible combination of rows from two tables, without needing a matching condition.**

Example: Generate every possible employee–shift combination, such as employee A with Morning, Evening, and Night shifts.

```
SELECT e.name, s.shift_name
FROM Employees e
CROSS JOIN Shifts s;
```

### **6. SELF JOIN**

**Use it when you need to compare or connect rows within the same table, commonly to find hierarchical relationships.**

Example: Find every employee alongside their manager's name using the `manager_id` column in the Employees table.

```
SELECT e.name AS employee,
       m.name AS manager
FROM Employees e
LEFT JOIN Employees m
    ON e.manager_id = m.emp_id;
```

### **Quick revision**

| Join       | What you get                        |
| ---------- | ----------------------------------- |
| INNER      | Only matching rows                  |
| LEFT       | All left rows + matching right rows |
| RIGHT      | All right rows + matching left rows |
| FULL OUTER | All rows from both tables           |
| CROSS      | Every possible combination          |
| SELF       | A table joined with itself          |

**One important interview concept:**

To find records in the left table that have NO match in the right table, use `LEFT JOIN` with `IS NULL`.

```
SELECT e.*
FROM Employees e
LEFT JOIN Departments d
    ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;
```

This is called an **ANTI JOIN pattern** and returns employees whose department does not exist.
