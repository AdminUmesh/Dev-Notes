ref, out, and in are **parameter modifiers**. They control how arguments are passed to methods.

All three pass an argument by reference, but each has different rules.

## 1. ref keyword

- Passes a variable by reference.
- The variable **must be initialized** before it is passed.
- The method can read and modify the value.
- Changes made inside the method are reflected in the original variable.

### Example

```csharp
using System;

class Program
{
    static void UpdateValue(ref int number)
    {
        number = 100;
    }

    static void Main()
    {
        int value = 10; // Must initialize

        UpdateValue(ref value);

        Console.WriteLine(value); // Output: 100
    }
}
```

**Explanation:** The method changes the original variable from `10` to `100`.

## 2. out keyword

- Passes a variable by reference.
- The variable **does not need to be initialized** before it is passed.
- The method **must assign a value** to the parameter before it returns.
- Commonly used when a method needs to return multiple values.

### Example

```csharp
using System;

class Program
{
    static void GetValue(out int number)
    {
        number = 100; // Must assign a value
    }

    static void Main()
    {
        int value; // Initialization is not required

        GetValue(out value);

        Console.WriteLine(value); // Output: 100
    }
}
```

**Explanation:** The method assigns `100` to the caller's variable.

## 3. in keyword

- Passes a variable by reference.
- The variable **must be initialized** before it is passed.
- The method can read the value but cannot modify it through that parameter.
- Useful for avoiding copies when passing large structs.

### Example

```csharp
using System;

class Program
{
    static void Display(in int number)
    {
        Console.WriteLine(number);

        // number = 100; // Compile-time error
    }

    static void Main()
    {
        int value = 10;

        Display(in value);

        Console.WriteLine(value); // Output: 10
    }
}
```

**Explanation:** The method can read the value but cannot assign a new value to the `in` parameter.

## 4. Difference between ref, out, and in

| Feature | ref | out | in |
|---|---|---|---|
| Passed by reference | Yes | Yes | Yes |
| Must be initialized before the call | Yes | No | Yes |
| Can read the incoming value | Yes | No, not before assigning it | Yes |
| Can assign through the parameter | Yes | Yes | No |
| Must be assigned inside the method | No | Yes, before returning | No |
| Main purpose | Read and modify a value | Return a value through a parameter | Read-only reference access |

## 5. Real-world example: Returning multiple values with out

Suppose you want to calculate the sum and multiplication of two numbers.

```csharp
using System;

class Program
{
    static void Calculate(
        int a,
        int b,
        out int sum,
        out int multiply)
    {
        sum = a + b;
        multiply = a * b;
    }

    static void Main()
    {
        int addition;
        int multiplication;

        Calculate(10, 5, out addition, out multiplication);

        Console.WriteLine("Sum: " + addition);
        Console.WriteLine("Multiply: " + multiplication);
    }
}
```

**Output:**

```text
Sum: 15
Multiply: 50
```

## 6. Notes

You can explain the three keywords like this:

- **ref:** Used when we want to pass an already initialized variable and allow the method to modify its original value.
- **out:** Used when we want a method to provide a value through a parameter. The caller does not need to initialize the variable first, but the method must assign it before returning.
- **in:** Used when we want to pass a variable by reference for read-only access through that parameter.

### Easy way to remember

- ref = Read + Write
- out = Output value
- in = Input only (read-only through the parameter)
