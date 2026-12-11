## C# Variable Scope and Lifetime

In C#, a variable's **scope** (where it can be used) and **lifetime** (how long it exists) depend on where it is declared.

## 1. Types of Variables Based on Declaration Location

| Declaration Location | Correct Term | Scope / Access | Lifetime |
|---|---|---|---|
| Outside all classes, directly in a namespace | Not allowed as an ordinary variable declaration | Top-level statements have their own rules | Program execution |
| Inside a class, outside methods | Field (instance or static) | Depends on its access modifier; accessible to class members | Instance field: while object exists; static field: while type is loaded |
| Inside a method or block | Local variable | Only inside that method or block after declaration | Until execution leaves its scope |
| In a method parameter list | Parameter | Inside that method | During the method call |
| In a constructor parameter list | Parameter | Inside that constructor | During the constructor call |
| In a property accessor | Local variable, if declared there | Only inside that accessor | During accessor execution |
| Inside a `for`, `foreach`, `using`, or `catch` construct | Local variable / iteration variable | Limited to the relevant construct or block | During that scope |

## 2. Important Points

- C# does not allow ordinary namespace-level variables such as `int count;` outside a class or struct.
- A variable declared inside a class but outside methods is called a **Field**.
- A variable declared inside a method is called a **Local Variable**.
- A variable passed to a method is called a **Parameter**.
- Scope determines where a variable can be accessed.
- Lifetime determines how long a variable exists.

## 3. Example

\`\`\`csharp
public class Employee
{
    // Instance field
    private int age = 25;

    public void Display()
    {
        // Local variable
        int score = 100;

        Console.WriteLine(age);   // Accessible
        Console.WriteLine(score); // Accessible
    }

    public void Update()
    {
        Console.WriteLine(age);   // Accessible

        // Console.WriteLine(score);
        // Error: score is outside its scope
    }
}
\`\`\`

## 4. Quick Revision

| Term | Meaning |
|---|---|
| Field | Variable declared inside a class, outside methods |
| Local Variable | Variable declared inside a method or block |
| Parameter | Variable declared in a method or constructor signature |
| Instance Field | Separate copy for every object |
| Static Field | Shared copy belonging to the class |

**Remember:**
- Field = Class-level data
- Local Variable = Method-level data
- Parameter = Input passed to a method
- Scope = Where it can be accessed
- Lifetime = How long it exists

### Example: field vs local variable

``` csharp
public class Employee
{
    private int age = 25;       // Instance field

    public void Display()
    {
        int score = 100;        // Local variable
        Console.WriteLine(age); // Can access field
        Console.WriteLine(score);
    }

    public void Update()
    {
        Console.WriteLine(age); // Can access field
        // Console.WriteLine(score); // Error: score is out of scope
    }
}
```

## 2. Fields: instance and static

A **field** is a variable declared directly inside a class/struct,
outside methods, properties, and constructors.

### Instance field (non-static)

Each object gets its own copy.

``` csharp
public class Employee
{
    public string Name;
}

var first = new Employee();
var second = new Employee();

first.Name = "Asha";
second.Name = "Ravi";
// first.Name is Asha; second.Name is Ravi
```

### Static field

One shared copy belongs to the type, not to each object. Access it using
the class name.

``` csharp
public class Employee
{
    public static int EmployeeCount;
}

Employee.EmployeeCount++;
```

Use `static` for data genuinely shared by all instances, such as a
shared counter. Avoid using mutable static data for per-user or
per-request information.

## 3. Access modifiers (who can access a member?)

Access modifiers can be used with fields, properties, methods, and types
where permitted.

## Access Modifiers in C#

Access modifiers define **where a class, field, property, or method can be accessed**.

| Modifier | Access / Visibility |
|---|---|
| `public` | Accessible from anywhere, provided the containing type is accessible. |
| `private` | Accessible only within the containing class or struct. |
| `protected` | Accessible within the containing class and its derived classes. |
| `internal` | Accessible anywhere within the same assembly (`.dll` or `.exe`). |
| `protected internal` | Accessible within the same assembly OR from derived classes in other assemblies. |
| `private protected` | Accessible within the containing class and derived classes in the same assembly. |
| `file` | Used with top-level types; accessible only within the same source file. |

### Example

```csharp
public class Employee
{
    public string Name;
    private decimal Salary;
    protected int Age;
    internal string Department;
}

A class member with no access modifier defaults to `private`. A
top-level class defaults to `internal`.

### Public vs private field

``` csharp
public class Employee
{
    public string Name;       // Other code can access it
    private decimal salary;   // Only Employee can access it
}
```

Prefer private fields and public properties over public fields so
validation and rules can be added safely.

## 4. Other useful variable/member modifiers

## C# Variable and Member Keywords

| Keyword | Meaning |
|---|---|
| `static` | Belongs to the class/type rather than an individual object. Shared by all objects. |
| `const` | Compile-time constant. Its value must be assigned at declaration and cannot be changed. Implicitly static. |
| `readonly` | Field that can be assigned at declaration or inside the constructor. A `static readonly` field can be assigned in a static constructor. |
| `volatile` | Prevents certain compiler and processor optimizations for supported fields. It is not a replacement for locks or thread-safe operations. |
| `ref` | Passes a variable by reference. The method can read and modify the caller's variable. |
| `out` | Passes a variable by reference. The method must assign it before returning. |
| `in` | Passes an argument by readonly reference. The method cannot modify it through that parameter. |
| `var` | Allows the compiler to infer the variable's type. It is still strongly typed. |
| `dynamic` | Defers member and operation checking until runtime instead of compile time. |
| `object` | Base type of all .NET types. Value types can be converted to `object` through boxing. |

## Examples

### 1. static

```csharp
public class Employee
{
    public static int Count = 0;
}

Employee.Count++;

`ref`, `out`, and `in` describe parameter passing, not access modifiers.

### const vs readonly

``` csharp
public class Settings
{
    public const int MaxUsers = 100;
    public readonly DateTime CreatedAt;

    public Settings()
    {
        CreatedAt = DateTime.Now;
    }
}
```

-   `const`: fixed compile-time value.
-   `readonly`: assigned at declaration or in the relevant constructor;
    can be initialized at runtime.

## 5. What is a property?

A **property** is a class/struct member that provides controlled access
to a value. It looks like a field when used, but it uses accessors
(`get`, `set`, or `init`).

### Auto-implemented property

``` csharp
public class Employee
{
    public string Name { get; set; }
}
```

``` csharp
var employee = new Employee();
employee.Name = "Asha";               // set
Console.WriteLine(employee.Name);     // get
```

The compiler creates a hidden backing field for an auto-property.

### Read-only property

``` csharp
public string EmployeeCode { get; }
```

Can be assigned during initialization or in the constructor.

### Private setter

``` csharp
public decimal Salary { get; private set; }
```

Other code can read it, but only the containing class can set it.

### Init-only property

``` csharp
public int Id { get; init; }
```

Can be set during object initialization, but not normally changed
afterward.

``` csharp
var employee = new Employee { Id = 10 };
```

### Property with validation (full property)

``` csharp
public class Employee
{
    private int age;

    public int Age
    {
        get { return age; }
        set
        {
            if (value < 18)
                throw new ArgumentException("Age must be 18 or above.");

            age = value;
        }
    }
}
```

`value` is the implicit value being assigned in a `set` or `init`
accessor.

### Expression-bodied property

``` csharp
public decimal AnnualSalary => MonthlySalary * 12;
public decimal MonthlySalary { get; set; }
```

This is a calculated, read-only property.

### Static property

``` csharp
public static string CompanyName { get; set; }
```

Access it using `Employee.CompanyName`.

### Access modifiers on accessors

``` csharp
public string Name { get; private set; }
```

The property is public, but its setter is private. Only one accessor can
have a more restrictive access modifier, and the property itself must
have an explicit access modifier.

## 6. Field vs property vs local variable vs method

## Difference Between Local Variable, Field, Property and Method in C#

| Member | Purpose | Example |
|---|---|---|
| Local Variable | Stores temporary data inside a method or block. | `int total = 10;` |
| Field | Stores data in an object (instance field) or on a type (static field). | `private int age;` |
| Property | Provides controlled access to read, write, or calculate data. | `public int Age { get; set; }` |
| Method | Performs an action or operation (business logic). | `CalculateSalary()` |

## Example

```csharp
public class Employee
{
    // Field
    private int age;

    // Property
    public string Name { get; set; }

    // Method
    public void Display()
    {
        // Local variable
        int total = 10;

        Console.WriteLine(Name);
        Console.WriteLine(age);
        Console.WriteLine(total);
    }
}

## 7. Complete example

``` csharp
public class Employee
{
    // Static field: shared by all employees
    private static int employeeCount;

    // Instance field: separate for each employee
    private decimal salary;

    // Property with controlled access
    public string Name { get; set; }

    public decimal Salary
    {
        get { return salary; }
        private set
        {
            if (value >= 0)
                salary = value;
        }
    }

    // Static property: belongs to the class
    public static int EmployeeCount => employeeCount;

    public Employee(string name, decimal salary)
    {
        Name = name;
        Salary = salary;
        employeeCount++;
    }

    // Method
    public decimal CalculateAnnualSalary()
    {
        decimal bonus = 5000; // Local variable
        return (Salary * 12) + bonus;
    }
}
```

Usage:

``` csharp
var employee = new Employee("Asha", 50000);

Console.WriteLine(employee.Name);
Console.WriteLine(employee.CalculateAnnualSalary());
Console.WriteLine(Employee.EmployeeCount);
```

## 8. Interview quick revision

-   **Variable:** A named storage location for a value.
-   **Field:** A variable declared directly in a class/struct.
-   **Local variable:** Declared inside a method or block; usable only
    within its scope.
-   **Instance field:** Each object has its own copy.
-   **Static field:** One shared copy belongs to the type.
-   **Public:** Accessible wherever the containing type is accessible.
-   **Private:** Accessible only inside the containing type.
-   **Property:** Provides controlled access to data through accessors.
-   **Method:** Performs an operation or business logic.
-   **Can a property have only `get`?** Yes.
-   **Can a property have only `set`?** Yes, though less common.
-   **Is an auto-property a field?** No. It is a property; the compiler
    generates a hidden backing field.
-   **Is `var` a dynamic type?** No. `var` is compile-time type
    inference; `dynamic` defers binding to runtime.

**Easy memory trick:** Local variable = temporary method data; field =
stored class/object data; property = controlled access to data; static =
shared by the type; method = action.
