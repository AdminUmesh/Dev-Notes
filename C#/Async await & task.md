# Async, Await, and Task (Asynchronous vs Synchronous)

## 1. Task
- `Task` represents an operation that may complete in the future.
- `Task<T>` represents an operation that produces a result of type `T`.
- A `Task` does **not** necessarily create a new thread.
- `Task.FromResult(500)` creates an already-completed `Task<int>` containing `500`.

```csharp
public Task<int> GetNumber()
{
    return Task.FromResult(500);
}
```
### Task Calling
```csharp
Task<int> task = GetNumber();       // Without await
int result = await GetNumber();    // With await
```

## 2. async
- `async` makes a method asynchronous, allowing it to use `await` without blocking the current thread while waiting.
- An async method commonly returns `Task`, `Task<T>`, `ValueTask`, `ValueTask<T>` or `void`.
- `async` does not automatically create a new thread.
- `async` does not force you to use `await`. Its Optional

```csharp
public async Task<int> GetNumberAsync()
{
    return 500;
}
```

## 3. await
- `await` asynchronously waits for an awaitable operation to complete.
- While waiting for asynchronous I/O, the current thread does not need to remain blocked.
- `await` pauses the method while an operation (e.g., database query) is processing. The current thread is free to handle other work.
- For `Task<T>`, `await` gives you the result of type `T`.
- Its not compulsary to use await inside a async method and a <Task T> method.

```csharp
int result = await GetNumberAsync();
```

## 4. Task<T> vs async Task<T>

### Task<T> without async

```csharp
public Task<int> GetNumber()
{
    return Task.FromResult(500);
}
```

This returns an already-completed task. No asynchronous work or waiting happens here.

### async Task<T>

```csharp
public async Task<int> GetNumberAsync()
{
    await Task.Delay(1000);
    return 500;
}
```

This performs an asynchronous delay, then completes with the result `500`.

**Important:** In an `async Task<int>` method, return an `int` (`return 500;`), not a `Task<int>` (`return Task.FromResult(500);`).

## 5. Calling a Task-returning method

Both forms below are valid:

```csharp
// Keep the Task without awaiting it
Task<int> task = GetNumber();

// Await it to get the integer result
int result = await GetNumber();
```

Use `await` when you need the result before continuing. If you keep the Task, you can await that variable later:

```csharp
Task<int> task = GetNumber();
int result = await task;
```

## Synchronous Programming
- Executes instructions one after another.
- The current thread waits (is blocked) until the current operation finishes.
- A slow operation, such as a database query, can keep the thread occupied while it waits.

```csharp
public List<Employee> GetEmployees()
{
    return _db.Employees.ToList();
}
```

## Asynchronous Programming
- Allows a method to wait for an operation without blocking the current thread.
- While an I/O operation (such as a database query or HTTP request) is in progress, the thread can do other work.
- When the operation completes, the method resumes and processes the result.

```csharp
public async Task<List<Employee>> GetEmployeesAsync()
{
    return await _db.Employees.ToListAsync();
}
```

## Quick Comparison

| Synchronous | Asynchronous |
|---|---|
| Blocks the current thread while waiting. | Can wait without blocking the current thread. |
| Often returns `int`, `List<T>`, etc. directly. | Commonly returns `Task` or `Task<T>`. |
| Useful for straightforward operations. | Especially useful for I/O-bound work, such as database and HTTP calls. |