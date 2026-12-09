## Topics at a glance

| Topic | SQL Server syntax | Purpose |
|---|---|---|
| Variables | `DECLARE`, `SET` | Store values |
| Conditions | `IF`, `ELSE` | Execute code based on a condition |
| Main loop | `WHILE` | Repeat statements while a condition is true |
| Row-by-row processing | `CURSOR` | Fetch and process query rows one at a time |
| Loop inside a loop | Nested `WHILE` | Repeat one loop inside another |
| Exit a loop | `BREAK` | Exit the innermost loop |
| Skip an iteration | `CONTINUE` | Skip to the next iteration |
| Error handling | `BEGIN TRY`, `BEGIN CATCH` | Handle many runtime errors |
| Custom errors | `THROW` | Raise an error deliberately |
| Transactions | `BEGIN TRANSACTION`, `COMMIT`, `ROLLBACK` | Keep related data changes consistent |

## 1. Variables: DECLARE and SET

Use `DECLARE` to create a variable and `SET` to assign a value.

```sql
DECLARE @Salary DECIMAL(10, 2);

SET @Salary = 35000;

PRINT @Salary;
```

You can also assign a value while declaring:

```sql
DECLARE @Name VARCHAR(50) = 'Rahul';

PRINT @Name;
```

## 2. IF-ELSE conditions

`IF` runs a statement or block when a condition is true. `ELSE` runs when the condition is false.

### Example 1: Check even or odd

```sql
DECLARE @Number INT = 10;

IF @Number % 2 = 0
BEGIN
    PRINT 'Even number';
END
ELSE
BEGIN
    PRINT 'Odd number';
END;
```

### Example 2: Check whether an employee exists

```sql
DECLARE @EmployeeId INT = 3;

IF EXISTS (SELECT 1 FROM Employees WHERE Id = @EmployeeId)
BEGIN
    PRINT 'Employee exists';
END
ELSE
BEGIN
    PRINT 'Employee does not exist';
END;
```

### Example 3: Multiple conditions with ELSE IF

```sql
DECLARE @Marks INT = 75;

IF @Marks >= 80
    PRINT 'Grade A';
ELSE IF @Marks >= 60
    PRINT 'Grade B';
ELSE IF @Marks >= 40
    PRINT 'Grade C';
ELSE
    PRINT 'Fail';
```

## 3. WHILE loop

A `WHILE` loop repeats its statement block while its condition remains true. It is SQL Server's main procedural loop.

### Example 1: Print numbers from 1 to 5

```sql
DECLARE @i INT = 1;

WHILE @i <= 5
BEGIN
    PRINT @i;
    SET @i = @i + 1;
END;
```

### Example 4: BREAK

`BREAK` immediately exits the innermost `WHILE` loop.

```sql
DECLARE @i INT = 1;

WHILE @i <= 10
BEGIN
    IF @i = 5
        BREAK;

    PRINT @i;
    SET @i = @i + 1;
END;
```

Output: `1, 2, 3, 4`

### Example 5: CONTINUE

`CONTINUE` skips the rest of the current iteration and starts the next iteration. Update the counter before `CONTINUE` to avoid an infinite loop.

```sql
DECLARE @i INT = 0;

WHILE @i < 5
BEGIN
    SET @i = @i + 1;

    IF @i = 3
        CONTINUE;

    PRINT @i;
END;
```

Output: `1, 2, 4, 5`

## 4. Nested WHILE loop

A nested loop means a loop inside another loop. The inner loop completes its iterations for each iteration of the outer loop.

### Example: Print a 3 x 3 number pattern

```sql
DECLARE @i INT = 1;
DECLARE @j INT;

WHILE @i <= 3
BEGIN
    SET @j = 1;

    WHILE @j <= 3
    BEGIN
        PRINT CONCAT(@i, ' ', @j);
        SET @j = @j + 1;
    END;

    SET @i = @i + 1;
END;
```

Output:

```text
1 1
1 2
1 3
2 1
2 2
2 3
3 1
3 2
3 3
```

## 5. CURSOR

A cursor lets you fetch and process the rows returned by a query one at a time.

Use a cursor only when row-by-row processing is genuinely required. For many updates or calculations, a set-based query is usually simpler and faster.

### Example: Print employee names one by one

```sql
DECLARE @Name VARCHAR(50);

DECLARE EmployeeCursor CURSOR LOCAL FAST_FORWARD FOR
SELECT Name
FROM Employees
ORDER BY Id;

OPEN EmployeeCursor;

FETCH NEXT FROM EmployeeCursor INTO @Name;

WHILE @@FETCH_STATUS = 0
BEGIN
    PRINT @Name;

    FETCH NEXT FROM EmployeeCursor INTO @Name;
END;

CLOSE EmployeeCursor;
DEALLOCATE EmployeeCursor;
```

Output:

```text
Rahul
Amit
Priya
Neha
Raj
```

### Cursor steps

| Step | Statement | Purpose |
|---|---|---|
| 1 | `DECLARE CURSOR` | Define the query and cursor |
| 2 | `OPEN` | Execute the cursor query and open it |
| 3 | `FETCH NEXT` | Fetch the next row |
| 4 | `@@FETCH_STATUS` | Check whether the last fetch succeeded |
| 5 | `CLOSE` | Close the cursor |
| 6 | `DEALLOCATE` | Release the cursor resources |

`@@FETCH_STATUS = 0` means the last fetch succeeded.

### Important cursor note

Use `LOCAL FAST_FORWARD` for a simple, forward-only, read-only cursor scoped to the current batch, stored procedure, or trigger. Always close and deallocate a cursor when finished.

## 6. TRY-CATCH: Exception handling

SQL Server uses `BEGIN TRY ... END TRY` and `BEGIN CATCH ... END CATCH` to handle many runtime errors.

### Example 1: Handle divide-by-zero

```sql
BEGIN TRY
    DECLARE @A INT = 10;
    DECLARE @B INT = 0;
    DECLARE @Result INT;

    SET @Result = @A / @B;

    PRINT @Result;
END TRY
BEGIN CATCH
    PRINT 'Something went wrong';
    PRINT ERROR_MESSAGE();
END CATCH;
```

The division causes an error, so execution moves to the `CATCH` block.

### Useful ERROR functions

| Function | Returns |
|---|---|
| `ERROR_MESSAGE()` | Error message text |
| `ERROR_NUMBER()` | Error number |
| `ERROR_LINE()` | Line number where the error occurred |
| `ERROR_PROCEDURE()` | Name of the stored procedure or trigger, if applicable |
| `ERROR_SEVERITY()` | Error severity |
| `ERROR_STATE()` | Error state |

### Example 2: Display error details

```sql
BEGIN TRY
    DECLARE @A INT = 10;
    DECLARE @B INT = 0;

    SELECT @A / @B AS Result;
END TRY
BEGIN CATCH
    SELECT
        ERROR_NUMBER() AS ErrorNumber,
        ERROR_MESSAGE() AS ErrorMessage,
        ERROR_LINE() AS ErrorLine,
        ERROR_PROCEDURE() AS ErrorProcedure,
        ERROR_SEVERITY() AS ErrorSeverity,
        ERROR_STATE() AS ErrorState;
END CATCH;
```

## 7. THROW: Raise a custom error

Use `THROW` when you want to raise an error deliberately. A new custom error number must be 50000 or higher.

```sql
DECLARE @Salary INT = 10000;

BEGIN TRY
    IF @Salary < 15000
    BEGIN
        THROW 50001, 'Salary must be at least 15000', 1;
    END;

    PRINT 'Salary is valid';
END TRY
BEGIN CATCH
    PRINT ERROR_MESSAGE();
END CATCH;
```

Key points:
- `THROW` raises an error.
- `CATCH` handles the error if it is caught by the TRY-CATCH scope.
- `THROW;` without arguments inside a `CATCH` block rethrows the original error.

## 8. Transactions with TRY-CATCH

A transaction groups data changes so they can be committed together or rolled back if something goes wrong.

### Example: Roll back an update after an error

```sql
BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE Employees
    SET Salary = 50000
    WHERE Id = 1;

    -- Deliberately raise an error to test rollback.
    THROW 50002, 'Testing transaction rollback', 1;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;

    PRINT ERROR_MESSAGE();
END CATCH;
```

Check the salary:

```sql
SELECT Id, Name, Salary
FROM Employees
WHERE Id = 1;
```

The salary should remain at its original value because the transaction was rolled back. In this demonstration, `THROW` happens before `COMMIT`, so `COMMIT` is not reached.