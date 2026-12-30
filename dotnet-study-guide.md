# .NET Study Guide: Theory + Practical

**Target version:** .NET 10 (LTS, C# 14). .NET 11 (C# 15) is newer but has standard-term support. Everything here is core material that carries forward.

## Contents
1. .NET fundamentals
2. Setup and CLI
3. C# basics
4. Object-oriented programming
5. Collections, generics, delegates and LINQ
6. Exceptions and resource management
7. Async programming
8. Memory and garbage collection
9. ASP.NET Core Web API
10. Dependency injection and middleware
11. Entity Framework Core
12. Mini project
13. Testing
14. SOLID and design patterns
15. Interview questions
16. Study plan

---

## 1. .NET Fundamentals

### Theory
**.NET** is a free, open-source, cross-platform developer platform. **C#** is the language; **.NET** is what compiles and runs it.

| Term | Meaning |
|---|---|
| CLR | Common Language Runtime. Runs code and handles memory, exceptions and threads |
| BCL | Base Class Library: `String`, `List<T>`, `File`, `HttpClient`, etc. |
| SDK | Tools to build apps (compiler, CLI, runtime) |
| Runtime | Only what is needed to run apps |
| IL | Intermediate Language produced by the C# compiler |
| JIT | Just-In-Time compiler that turns IL into machine code while running |
| AOT | Ahead-Of-Time compilation to native code at publish time |
| Assembly | A compiled `.dll` or `.exe` |
| NuGet | Package manager |

**Execution flow**

```
C# source → C# compiler (Roslyn) → IL in assembly → CLR + JIT → machine code
```

**The family**

| Name | Notes |
|---|---|
| .NET Framework (up to 4.8.x) | Windows only, legacy, still maintained |
| .NET Core (1.0 to 3.1) | Cross-platform rewrite |
| .NET 5 and later | The unified successor, simply called ".NET" |

**LTS** releases get 3 years of support; **STS** releases get 2.

---

## 2. Setup and CLI

Install the .NET 10 SDK from https://dotnet.microsoft.com/download and use Visual Studio, VS Code (with C# Dev Kit) or Rider.

```bash
dotnet --info                 # check installation
dotnet new console -n Hello   # create a project
cd Hello
dotnet run                    # build and run
dotnet build                  # compile only
dotnet test                   # run tests
dotnet add package <Name>     # add a NuGet package
dotnet publish -c Release     # prepare for deployment
```

`Program.cs` (top-level statements, so no `Main` method is needed):

```csharp
Console.Write("Your name: ");
string? name = Console.ReadLine();
Console.WriteLine($"Hello, {name}!");
```

---

## 3. C# Basics

### Theory: value types vs reference types

| | Value type | Reference type |
|---|---|---|
| Examples | `int`, `double`, `bool`, `struct`, `enum` | `class`, `string`, arrays, interfaces |
| Variable holds | The data itself | A reference to the object |
| Assignment copies | The value | The reference |
| Default | Zero-like value | `null` |

Where a value lives depends on context. "Value types are always on the stack" is **wrong**: a value-type field inside a class lives on the heap with that object.

`string` is a reference type but **immutable**. Use `StringBuilder` for many concatenations in a loop.

**Boxing** wraps a value type in an object (heap allocation). **Unboxing** extracts it.

### Practical

```csharp
int age = 21;
double price = 99.5;
decimal money = 1000.75m;   // use decimal for money
var city = "Pune";          // type inferred, still strongly typed
int? score = null;          // nullable value type
Console.WriteLine(score ?? 0);

// Switch expression
string Grade(int marks) => marks switch
{
    >= 90 => "A",
    >= 75 => "B",
    >= 50 => "C",
    _     => "Fail"
};

// Loops
for (int i = 1; i <= 3; i++) Console.WriteLine(i);
foreach (var ch in city) Console.Write(ch);

// Safe parsing
if (int.TryParse("42", out int n)) Console.WriteLine(n + 1);
```

**`ref`, `out`, `in`**
- `ref`: pass by reference; must be initialised first.
- `out`: the method must assign it before returning.
- `in`: passed by reference, read-only.

**`const` vs `readonly`:** `const` is fixed at compile time. `readonly` can be set at declaration or in a constructor.

**Exercises**
1. FizzBuzz for 1 to 100.
2. Check whether a string is a palindrome.
3. Find the second-largest number in an array without sorting.

---

## 4. Object-Oriented Programming

### Theory

| Pillar | Meaning |
|---|---|
| Encapsulation | Hide internal state; expose controlled access |
| Inheritance | A class reuses and extends another |
| Polymorphism | Same call, different behaviour |
| Abstraction | Expose what it does, hide how |

| Abstract class | Interface |
|---|---|
| Can hold instance fields and constructors | Cannot hold instance fields |
| A class inherits only one | A class implements many |
| "is-a" with shared state | "can-do" contract |

Interfaces can also have default implementations.

**Access modifiers:** `public`, `private`, `protected`, `internal` (same assembly), `protected internal`, `private protected`.

### Practical

```csharp
var shapes = new List<Shape> { new Circle(2), new Rectangle(3, 4) };
foreach (var s in shapes)
    Console.WriteLine(s.Describe());

public abstract class Shape
{
    public abstract double Area();
    public virtual string Describe() => $"{GetType().Name}: {Area():F2}";
}

public class Circle(double radius) : Shape      // primary constructor
{
    public override double Area() => Math.PI * radius * radius;
}

public class Rectangle(double w, double h) : Shape
{
    public override double Area() => w * h;
}
```

**Encapsulation**

```csharp
public class BankAccount
{
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(amount);
        Balance += amount;
    }

    public bool TryWithdraw(decimal amount)
    {
        if (amount <= 0 || amount > Balance) return false;
        Balance -= amount;
        return true;
    }
}
```

**Records** give value-based equality and are ideal for data objects.

```csharp
public record Student(int Id, string Name);

var a = new Student(1, "Asha");
var b = a with { Name = "Ravi" };                 // copy with a change
Console.WriteLine(a == new Student(1, "Asha"));   // True
```

**`override` vs `new`:** `override` replaces a virtual method, so the runtime type decides. `new` only hides it, so the variable's declared type decides.

**Exercise:** Build a library system with `Book`, `Member` and `Library` classes that supports issue and return.

---

## 5. Collections, Generics, Delegates and LINQ

### Theory

| Collection | Use when | Typical lookup |
|---|---|---|
| `T[]` | Fixed size | O(1) by index |
| `List<T>` | Growable list | O(1) by index, O(n) search |
| `Dictionary<K,V>` | Lookup by key | O(1) average |
| `HashSet<T>` | Unique items | O(1) average |
| `Queue<T>` | First in, first out | |
| `Stack<T>` | Last in, first out | |

**Generics** give type safety and reuse without boxing.

A **delegate** is a type-safe reference to a method. `Func<>` returns a value, `Action<>` does not. An **event** is a delegate that outsiders can only subscribe to or unsubscribe from.

### Practical

```csharp
T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;

Func<int, int, int> add = (x, y) => x + y;
Action<string> log = msg => Console.WriteLine(msg);
log($"{add(2, 3)} {Max(10, 7)}");
```

**LINQ**

```csharp
var students = new[]
{
    new { Name = "Asha",  Dept = "CS", Marks = 88 },
    new { Name = "Ravi",  Dept = "IT", Marks = 72 },
    new { Name = "Meena", Dept = "CS", Marks = 95 }
};

var toppers = students.Where(s => s.Marks > 80)
                      .OrderByDescending(s => s.Marks)
                      .Select(s => s.Name);

var byDept = students.GroupBy(s => s.Dept)
                     .Select(g => new { Dept = g.Key, Avg = g.Average(s => s.Marks) });

foreach (var d in byDept) Console.WriteLine($"{d.Dept}: {d.Avg}");
```

**Deferred execution:** a LINQ query runs when you enumerate it, not when you define it. `ToList()` forces it to run.

**`IEnumerable<T>` vs `IQueryable<T>`:** `IEnumerable` filters in memory. `IQueryable` builds an expression that a provider (such as EF Core) can turn into SQL.

---

## 6. Exceptions and Resource Management

```csharp
try
{
    using var reader = new StreamReader("data.txt");   // disposed automatically
    Console.WriteLine(reader.ReadToEnd());
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"Missing: {ex.FileName}");
}
catch (IOException ex) when (ex.Message.Length > 0)    // exception filter
{
    Console.WriteLine(ex.Message);
}
finally
{
    Console.WriteLine("Always runs");
}
```

- Catch specific exceptions.
- Use `throw;` to rethrow and keep the stack trace (`throw ex;` resets it).
- Don't use exceptions for normal control flow.
- Implement `IDisposable` when you own resources such as files or connections.

---

## 7. Async Programming

### Theory
- `Task` represents work that completes later.
- `await` pauses the method without blocking the thread.
- Async suits **I/O-bound** work (database, HTTP, files). For **CPU-bound** work use `Task.Run` or `Parallel`.
- Async does not automatically mean a new thread.

### Practical

```csharp
async Task<string> FetchAsync(string name, int ms)
{
    await Task.Delay(ms);   // simulates I/O
    return $"{name} done";
}

var t1 = FetchAsync("A", 1000);
var t2 = FetchAsync("B", 1000);
var results = await Task.WhenAll(t1, t2);   // about 1s, not 2s
Console.WriteLine(string.Join(", ", results));
```

**Avoid**
- `.Result` and `.Wait()`: they block and can deadlock.
- `async void`, except for event handlers.
- Ignoring `CancellationToken` in long operations.

---

## 8. Memory and Garbage Collection

The **garbage collector (GC)** frees heap objects that are no longer reachable.

| Generation | Holds |
|---|---|
| Gen 0 | New, short-lived objects |
| Gen 1 | Survivors of Gen 0 |
| Gen 2 | Long-lived objects |

Large objects (85,000 bytes or more) go to the **Large Object Heap**.

**`Dispose` vs finalizer:** `Dispose` is called by your code (usually via `using`) for timely cleanup. A finalizer is run by the GC at an unpredictable time.

Memory leaks can still happen, for example through static collections or event subscriptions that are never removed.

---

## 9. ASP.NET Core Web API

### Theory
**REST** maps HTTP methods to operations on resources.

| Method | Purpose | Common success code |
|---|---|---|
| GET | Read | 200 |
| POST | Create | 201 |
| PUT | Replace | 200 or 204 |
| PATCH | Partial update | 200 or 204 |
| DELETE | Remove | 204 |

Common errors: 400 bad request, 401 not authenticated, 403 not allowed, 404 not found, 500 server error.

**Minimal APIs** are concise. **Controllers** give more structure for large applications. Both are fully supported.

### Practical

```bash
dotnet new webapi -n MyApi
cd MyApi
dotnet run
```

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/hello/{name}", (string name) => $"Hello, {name}");

app.Run();
```

**Controller style**

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet("{id:int}")]
    public ActionResult<string> Get(int id) =>
        id > 0 ? Ok($"Product {id}") : NotFound();
}
```

Controllers also need `builder.Services.AddControllers();` and `app.MapControllers();`.

---

## 10. Dependency Injection and Middleware

### Dependency injection
A class receives its dependencies instead of creating them. This gives loose coupling and easier testing.

| Lifetime | Instance created |
|---|---|
| Transient | Every time it is requested |
| Scoped | Once per HTTP request |
| Singleton | Once per application |

A singleton must not directly depend on a scoped service.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IGreeter, Greeter>();
var app = builder.Build();

app.MapGet("/greet/{name}", (string name, IGreeter g) => g.Greet(name));
app.Run();

public interface IGreeter { string Greet(string name); }
public class Greeter : IGreeter
{
    public string Greet(string name) => $"Namaste, {name}";
}
```

### Middleware
Components that form a request pipeline. **Order matters.**

```csharp
// place before app.Run()
app.Use(async (context, next) =>
{
    var sw = System.Diagnostics.Stopwatch.StartNew();
    await next();
    Console.WriteLine($"{context.Request.Path} took {sw.ElapsedMilliseconds} ms");
});
```

Typical order: exception handling → HTTPS redirection → routing → CORS → authentication → authorization → endpoints.

**Configuration** comes from `appsettings.json`, environment variables, user secrets and command-line arguments. Never commit passwords to source control.

**Authentication** asks "who are you?". **Authorization** asks "what may you do?". APIs commonly use JWT bearer tokens.

---

## 11. Entity Framework Core

### Theory
EF Core is an **ORM**: it maps C# classes to database tables.

| Concept | Meaning |
|---|---|
| `DbContext` | A session with the database |
| `DbSet<T>` | A table |
| Migration | Versioned schema change |
| Change tracking | EF notices edits and saves them |
| Code First | Classes define the schema |
| Database First | Code is generated from an existing database |

**Loading related data:** eager (`Include`), explicit, or lazy. The **N+1 problem** is one query for a list followed by one more per item; fix it with `Include` or a projection.

Use `AsNoTracking()` for read-only queries.

---

## 12. Mini Project: Student API

A complete CRUD API with SQLite.

```bash
dotnet new web -n StudentApi
cd StudentApi
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version "10.*"
dotnet add package Microsoft.EntityFrameworkCore.Design --version "10.*"
dotnet tool install --global dotnet-ef --version "10.*"
```

Replace `Program.cs` with:

```csharp
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext<AppDb>(o => o.UseSqlite("Data Source=students.db"));
var app = builder.Build();

var students = app.MapGroup("/students");

students.MapGet("/", async (AppDb db) =>
    await db.Students.AsNoTracking().ToListAsync());

students.MapGet("/{id:int}", async (int id, AppDb db) =>
    await db.Students.FindAsync(id) is { } s ? Results.Ok(s) : Results.NotFound());

students.MapPost("/", async (StudentDto dto, AppDb db) =>
{
    if (string.IsNullOrWhiteSpace(dto.Name))
        return Results.BadRequest("Name is required");

    var s = new Student { Name = dto.Name, Marks = dto.Marks };
    db.Students.Add(s);
    await db.SaveChangesAsync();
    return Results.Created($"/students/{s.Id}", s);
});

students.MapPut("/{id:int}", async (int id, StudentDto dto, AppDb db) =>
{
    if (string.IsNullOrWhiteSpace(dto.Name))
        return Results.BadRequest("Name is required");

    var s = await db.Students.FindAsync(id);
    if (s is null) return Results.NotFound();

    s.Name = dto.Name;
    s.Marks = dto.Marks;
    await db.SaveChangesAsync();
    return Results.NoContent();
});

students.MapDelete("/{id:int}", async (int id, AppDb db) =>
{
    var s = await db.Students.FindAsync(id);
    if (s is null) return Results.NotFound();

    db.Students.Remove(s);
    await db.SaveChangesAsync();
    return Results.NoContent();
});

app.Run();

public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Marks { get; set; }
}

public record StudentDto(string Name, int Marks);

public class AppDb(DbContextOptions<AppDb> options) : DbContext(options)
{
    public DbSet<Student> Students => Set<Student>();
}
```

Create the database and run:

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet run
```

Test it (use the port shown in your terminal):

```bash
curl -X POST http://localhost:5000/students -H "Content-Type: application/json" -d '{"name":"Asha","marks":90}'
curl http://localhost:5000/students
```

The `curl` syntax above is for bash. On Windows, Postman is an easy alternative.

**Extend it:** add marks validation (0 to 100), search by name, pagination, a `Course` relationship, a service layer and JWT authentication.

---

## 13. Testing

A **unit test** checks one piece in isolation. An **integration test** checks parts working together. Follow **Arrange, Act, Assert**.

```bash
dotnet new xunit -n MathTests
cd MathTests
dotnet test
```

```csharp
public static class Calculator
{
    public static int Add(int a, int b) => a + b;
}

public class CalculatorTests
{
    [Theory]
    [InlineData(2, 3, 5)]
    [InlineData(-1, 1, 0)]
    public void Add_ReturnsSum(int a, int b, int expected)
    {
        int result = Calculator.Add(a, b);
        Assert.Equal(expected, result);
    }
}
```

In a real project, keep the code under test in its own project and reference it from the test project.

---

## 14. SOLID and Design Patterns

| Letter | Principle | In short |
|---|---|---|
| S | Single Responsibility | One reason to change |
| O | Open/Closed | Extend without modifying |
| L | Liskov Substitution | Subtypes must work wherever the base type does |
| I | Interface Segregation | Small, focused interfaces |
| D | Dependency Inversion | Depend on abstractions |

Patterns worth knowing: **Singleton, Factory, Strategy, Repository, Observer, Mediator**.

**Strategy example**

```csharp
public interface IDiscount { decimal Apply(decimal amount); }
public class NoDiscount : IDiscount { public decimal Apply(decimal a) => a; }
public class FestivalDiscount : IDiscount { public decimal Apply(decimal a) => a * 0.9m; }

public class Checkout(IDiscount discount)
{
    public decimal Total(decimal amount) => discount.Apply(amount);
}
```

---

## 15. Interview Questions

Answer aloud first, then check.

| Question | Short answer |
|---|---|
| CLR vs BCL? | CLR runs code; BCL is the library of ready-made types |
| `==` vs `Equals`? | `==` is resolved at compile time and can be overloaded; `Equals` is a virtual method |
| `String` vs `StringBuilder`? | Immutable vs mutable buffer |
| `sealed`? | Prevents inheritance or further overriding |
| `static` class? | Cannot be instantiated; only static members |
| `IEnumerable` vs `List`? | A sequence you can iterate vs a concrete in-memory collection |
| `First` vs `Single`? | `Single` also throws if there is more than one match |
| `Task` vs `Thread`? | A task is a unit of work, often using the thread pool; a thread is an execution path |
| What is middleware? | A pipeline component handling requests and responses |
| Why DI? | Loose coupling and testability |

---

## 16. Study Plan (8 weeks)

| Week | Focus | Build |
|---|---|---|
| 1 | Sections 1 to 3 | Calculator, FizzBuzz |
| 2 | OOP | Library system |
| 3 | Collections and LINQ | Student report tool |
| 4 | Exceptions, async, GC | File processor |
| 5 | Web API, DI, middleware | In-memory to-do API |
| 6 | EF Core and SQL | Student API |
| 7 | Testing, SOLID, authentication | Add tests and JWT |
| 8 | Revision | Deploy a project and practise interview questions |

**Reference:** Microsoft Learn (https://learn.microsoft.com/dotnet).
