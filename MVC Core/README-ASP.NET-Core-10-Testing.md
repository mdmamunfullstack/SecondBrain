# ASP.NET Core 10 Testing Guide

A practical testing guide for a Clean Architecture application using
**ASP.NET Core 10, xUnit, Moq, Shouldly, MediatR, AutoMapper, EF Core,
SQLite, and WebApplicationFactory**.

This README describes three complementary test layers:

1.  **Unit tests** --- verify application business logic in isolation.
2.  **Persistence integration tests** --- verify EF Core, repositories,
    migrations, and database behaviour.
3.  **API integration tests** --- send HTTP requests through the ASP.NET
    Core pipeline and verify responses and persistence.

> The examples use a Category Management API. Replace project names,
> namespaces, entities, and routes to match your solution.

------------------------------------------------------------------------

## 1. Testing strategy

  --------------------------------------------------------------------------
  Test layer              What it verifies        Typical dependencies
  ----------------------- ----------------------- --------------------------
  Unit tests              A handler or service    xUnit, Moq, Shouldly
                          behaves correctly in    
                          isolation               

  Persistence integration EF Core mappings,       xUnit, EF Core SQLite
  tests                   migrations, repository  
                          queries, transactions,  
                          audit fields            

  API integration tests   Routing, middleware,    xUnit,
                          model binding,          `WebApplicationFactory`,
                          validation,             `HttpClient`, SQLite
                          controllers, MediatR,   
                          persistence, JSON       
                          responses               

  End-to-end tests        A user workflow across  Playwright or another
  (optional)              the deployed            browser automation tool
                          application             
  --------------------------------------------------------------------------

### Recommended solution layout

``` text
CategoryManagement.sln
|
+-- src/
|   +-- CategoryManagement.Domain/
|   +-- CategoryManagement.Application/
|   +-- CategoryManagement.Infrastructure/
|   +-- CategoryManagement.Web/
|
+-- tests/
    +-- CategoryManagement.UnitTests/
    +-- CategoryManagement.Persistence.IntegrationTests/
    +-- CategoryManagement.Api.IntegrationTests/
```

Keep the test projects separate so each test suite has a clear
responsibility.

------------------------------------------------------------------------

## 2. Prerequisites

-   .NET 10 SDK
-   Visual Studio 2026 or a compatible editor
-   EF Core tools (`dotnet-ef`) if you create migrations from the
    command line
-   Familiarity with dependency injection, EF Core, and xUnit

Check the SDK:

``` powershell
dotnet --version
```

Install or update EF Core CLI tools if required:

``` powershell
dotnet tool install --global dotnet-ef
# If already installed:
dotnet tool update --global dotnet-ef
```

Use compatible versions of all EF Core packages. The provider, runtime,
design, and tooling packages should use the same EF Core major version.

------------------------------------------------------------------------

## 3. Create the test projects

From the solution root:

``` powershell
dotnet new xunit -n CategoryManagement.UnitTests -f net10.0
dotnet new xunit -n CategoryManagement.Persistence.IntegrationTests -f net10.0
dotnet new xunit -n CategoryManagement.Api.IntegrationTests -f net10.0

dotnet sln add tests/CategoryManagement.UnitTests
dotnet sln add tests/CategoryManagement.Persistence.IntegrationTests
dotnet sln add tests/CategoryManagement.Api.IntegrationTests
```

Add project references:

``` powershell
dotnet add tests/CategoryManagement.UnitTests reference src/CategoryManagement.Application
dotnet add tests/CategoryManagement.UnitTests reference src/CategoryManagement.Domain

dotnet add tests/CategoryManagement.Persistence.IntegrationTests reference src/CategoryManagement.Infrastructure
dotnet add tests/CategoryManagement.Persistence.IntegrationTests reference src/CategoryManagement.Domain

dotnet add tests/CategoryManagement.Api.IntegrationTests reference src/CategoryManagement.Web
dotnet add tests/CategoryManagement.Api.IntegrationTests reference src/CategoryManagement.Application
dotnet add tests/CategoryManagement.Api.IntegrationTests reference src/CategoryManagement.Infrastructure
dotnet add tests/CategoryManagement.Api.IntegrationTests reference src/CategoryManagement.Domain
```

> Adjust paths if your projects are not under `src/` and `tests/`.
> `dotnet sln add` and `dotnet add ... reference` accept project paths.

Install test packages:

``` powershell
dotnet add tests/CategoryManagement.UnitTests package Moq
dotnet add tests/CategoryManagement.UnitTests package Shouldly

dotnet add tests/CategoryManagement.Persistence.IntegrationTests package Microsoft.EntityFrameworkCore.Sqlite
dotnet add tests/CategoryManagement.Persistence.IntegrationTests package Microsoft.EntityFrameworkCore.Design
dotnet add tests/CategoryManagement.Persistence.IntegrationTests package Shouldly

dotnet add tests/CategoryManagement.Api.IntegrationTests package Microsoft.AspNetCore.Mvc.Testing
dotnet add tests/CategoryManagement.Api.IntegrationTests package Microsoft.EntityFrameworkCore.Sqlite
dotnet add tests/CategoryManagement.Api.IntegrationTests package Shouldly
```

The xUnit project template includes the test SDK and xUnit packages.
Confirm the test projects reference compatible versions of
`Microsoft.NET.Test.Sdk`, `xunit`, and `xunit.runner.visualstudio`.

------------------------------------------------------------------------

# Part A --- Unit testing the Application layer

## 4. What to unit test

Unit tests should focus on application behaviour, for example:

-   Query handlers return the expected view models.
-   Command handlers call the expected repository methods.
-   Business rules produce the expected result.
-   Invalid input is rejected by the application's validation mechanism.
-   Exceptions and edge cases are handled as designed.

Do not use a real database in a unit test. Mock the handler's external
dependencies.

## 5. Example application code

Assume the application has:

``` csharp
public interface IAsyncRepository<T> where T : class
{
    Task<IReadOnlyList<T>> ListAllAsync();
    Task<T> AddAsync(T entity);
}
```

A query handler might look like:

``` csharp
public class GetCategoriesListQueryHandler
    : IRequestHandler<GetCategoriesListQuery, List<CategoryListVm>>
{
    private readonly IAsyncRepository<Category> _repository;
    private readonly IMapper _mapper;

    public GetCategoriesListQueryHandler(
        IAsyncRepository<Category> repository,
        IMapper mapper)
    {
        _repository = repository;
        _mapper = mapper;
    }

    public async Task<List<CategoryListVm>> Handle(
        GetCategoriesListQuery request,
        CancellationToken cancellationToken)
    {
        var categories = await _repository.ListAllAsync();

        return _mapper.Map<List<CategoryListVm>>(categories);
    }
}
```

## 6. Create a mock repository

`Mocks/MockCategoryRepository.cs`:

``` csharp
using Moq;
using CategoryManagement.Domain.Entities;
using CategoryManagement.Application.Contracts.Persistence;

public static class MockCategoryRepository
{
    public static Mock<IAsyncRepository<Category>> Create()
    {
        var categories = new List<Category>
        {
            new() { Id = 1, Name = "Programming", Description = "Programming" },
            new() { Id = 2, Name = "Database", Description = "Database" },
            new() { Id = 3, Name = "Architecture", Description = "Architecture" },
            new() { Id = 4, Name = "DevOps", Description = "DevOps" }
        };

        var mock = new Mock<IAsyncRepository<Category>>();

        mock.Setup(x => x.ListAllAsync())
            .ReturnsAsync(() => categories.ToList());

        mock.Setup(x => x.AddAsync(It.IsAny<Category>()))
            .ReturnsAsync((Category category) =>
            {
                category.Id = categories.Count + 1;
                categories.Add(category);
                return category;
            });

        return mock;
    }
}
```

Returning a copy from `ListAllAsync` prevents callers from accidentally
changing the test's backing list.

## 7. Test a query handler

`Features/Categories/GetCategoriesListQueryHandlerTests.cs`:

``` csharp
using AutoMapper;
using Shouldly;
using Xunit;

public class GetCategoriesListQueryHandlerTests
{
    private readonly Mock<IAsyncRepository<Category>> _repository;
    private readonly IMapper _mapper;

    public GetCategoriesListQueryHandlerTests()
    {
        _repository = MockCategoryRepository.Create();

        var configuration = new MapperConfiguration(cfg =>
        {
            cfg.AddProfile<MappingProfile>();
        });

        _mapper = configuration.CreateMapper();
    }

    [Fact]
    public async Task Handle_WhenCategoriesExist_ReturnsMappedCategories()
    {
        // Arrange
        var handler = new GetCategoriesListQueryHandler(
            _repository.Object,
            _mapper);

        var query = new GetCategoriesListQuery();

        // Act
        var result = await handler.Handle(
            query,
            CancellationToken.None);

        // Assert
        result.ShouldNotBeNull();
        result.ShouldBeOfType<List<CategoryListVm>>();
        result.Count.ShouldBe(4);
        result[0].Name.ShouldBe("Programming");

        _repository.Verify(
            x => x.ListAllAsync(),
            Times.Once);
    }
}
```

If the installed AutoMapper version has a different
`MapperConfiguration` constructor, use the API supported by that version
or construct the mapper through the application's registration. Do not
add logging dependencies solely to satisfy a test without checking the
installed version's API.

## 8. Test a command handler

Example:

``` csharp
[Fact]
public async Task Handle_WhenCommandIsValid_AddsCategory()
{
    // Arrange
    var repository = MockCategoryRepository.Create();

    var handler = new CreateCategoryCommandHandler(repository.Object);

    var command = new CreateCategoryCommand
    {
        Name = "Testing",
        Description = "Testing category"
    };

    // Act
    var newId = await handler.Handle(
        command,
        CancellationToken.None);

    // Assert
    newId.ShouldBeGreaterThan(0);

    repository.Verify(
        x => x.AddAsync(It.Is<Category>(c =>
            c.Name == "Testing" &&
            c.Description == "Testing category")),
        Times.Once);
}
```

The exact assertions should match the handler's real contract. If
validation is implemented with a MediatR pipeline behaviour, test the
validator and the pipeline behaviour as appropriate; a handler does not
automatically validate a command unless that behaviour is wired into the
tested execution path.

### Unit test checklist

-   [ ] Happy path
-   [ ] Empty result
-   [ ] Invalid input / validation
-   [ ] Boundary values
-   [ ] Dependency called the expected number of times
-   [ ] Exception behaviour
-   [ ] Mapping correctness

------------------------------------------------------------------------

# Part B --- Persistence integration testing

## 9. What to integration test

Persistence tests use a real relational provider rather than mocking EF
Core.

Test:

-   EF Core entity configuration and relationships
-   Repository queries and writes
-   Migrations
-   Constraints and transactions
-   Audit fields set by `SaveChanges` / `SaveChangesAsync`
-   Data can be read back after saving

SQLite is useful for fast, disposable relational tests. However, SQLite
is not SQL Server. SQL Server-specific types, functions, collation, raw
SQL, computed columns, and provider-specific behaviour require tests
against SQL Server as well.

## 10. Audit entity and DbContext example

`AuditableEntity.cs`:

``` csharp
public abstract class AuditableEntity
{
    public DateTime CreatedDate { get; set; }
    public string CreatedBy { get; set; } = string.Empty;
    public DateTime? LastModifiedDate { get; set; }
    public string? LastModifiedBy { get; set; }
}
```

`Category.cs`:

``` csharp
public class Category : AuditableEntity
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
}
```

`CategoryManagementDbContext.cs`:

``` csharp
public class CategoryManagementDbContext : DbContext
{
    public CategoryManagementDbContext(
        DbContextOptions<CategoryManagementDbContext> options)
        : base(options)
    {
    }

    public DbSet<Category> Categories => Set<Category>();

    public override Task<int> SaveChangesAsync(
        CancellationToken cancellationToken = default)
    {
        foreach (var entry in ChangeTracker.Entries<AuditableEntity>())
        {
            if (entry.State == EntityState.Added)
            {
                entry.Entity.CreatedDate = DateTime.UtcNow;
                entry.Entity.CreatedBy = "System";
            }
            else if (entry.State == EntityState.Modified)
            {
                entry.Entity.LastModifiedDate = DateTime.UtcNow;
                entry.Entity.LastModifiedBy = "System";
            }
        }

        return base.SaveChangesAsync(cancellationToken);
    }
}
```

For a production application, prefer an injected current-user
abstraction instead of hardcoding `"System"`. Also consider overriding
synchronous `SaveChanges` if the application permits synchronous saves.

## 11. SQLite migration strategy

The integration test must apply migrations using the same provider for
which those migrations were generated.

**Do not assume SQL Server migrations can be applied to SQLite.**
Provider-specific migrations may contain incompatible SQL or model
configuration.

Recommended options:

1.  Use a dedicated SQLite migrations assembly for SQLite tests.
2.  Use SQL Server Testcontainers for tests that must validate the SQL
    Server migrations and provider behaviour.
3.  Share the SQLite migrations assembly between persistence and API
    test projects rather than generating duplicate migration sets.

If using a dedicated migration assembly, configure the DbContext with
that assembly when generating and applying migrations:

``` csharp
options.UseSqlite(
    connectionString,
    sqlite => sqlite.MigrationsAssembly(
        typeof(SqliteMigrationMarker).Assembly.FullName));
```

The migration assembly must actually contain migrations for the tested
DbContext and SQLite provider.

Create migrations using a design-time factory configured for SQLite,
then run a command similar to:

``` powershell
dotnet ef migrations add InitialSqlite `
  --project tests/CategoryManagement.Persistence.IntegrationTests `
  --startup-project src/CategoryManagement.Web `
  --context CategoryManagementDbContext `
  --output-dir Migrations/Sqlite
```

Adjust the project paths and startup configuration to your solution.
Confirm the design-time factory is discovered and uses SQLite. If the
startup project cannot construct the context, use a suitable design-time
factory and explicit `--project` / `--startup-project` configuration.

## 12. Persistence test with a unique temporary database

Example:

``` csharp
using Microsoft.EntityFrameworkCore;
using Shouldly;
using Xunit;

public class CategoryManagementDbContextTests
{
    [Fact]
    public async Task SaveChangesAsync_SetsAuditProperties()
    {
        var databasePath = Path.Combine(
            Path.GetTempPath(),
            $"CategoryTest_{Guid.NewGuid():N}.db");

        var connectionString = $"Data Source={databasePath}";

        var options = new DbContextOptionsBuilder<CategoryManagementDbContext>()
            .UseSqlite(
                connectionString,
                sqlite => sqlite.MigrationsAssembly(
                    typeof(SqliteMigrationMarker).Assembly.FullName))
            .Options;

        try
        {
            // Arrange and persist
            await using (var context =
                new CategoryManagementDbContext(options))
            {
                await context.Database.MigrateAsync();

                context.Categories.Add(new Category
                {
                    Name = "Programming",
                    Description = "Programming category"
                });

                await context.SaveChangesAsync();
            }

            // Read with a fresh context to verify persisted data
            await using (var context =
                new CategoryManagementDbContext(options))
            {
                var saved = await context.Categories
                    .AsNoTracking()
                    .SingleAsync(x => x.Name == "Programming");

                saved.CreatedBy.ShouldBe("System");
                saved.CreatedDate.ShouldNotBe(default);
                saved.Id.ShouldBeGreaterThan(0);
            }
        }
        finally
        {
            // Ensure all contexts/connections have been disposed before deleting.
            if (File.Exists(databasePath))
                File.Delete(databasePath);
        }
    }
}
```

`SqliteMigrationMarker` is a type in the assembly containing the SQLite
migrations. Replace it with your actual migration marker type.

### Why use `MigrateAsync()` instead of `EnsureCreatedAsync()`?

-   `MigrateAsync()` applies EF Core migrations.
-   `EnsureCreatedAsync()` creates a schema directly and bypasses the
    migrations pipeline.
-   If migrations are part of what you want to test, use
    `MigrateAsync()`.

### Persistence test checklist

-   [ ] Migrations apply successfully
-   [ ] Entity can be inserted and read back
-   [ ] Update persists
-   [ ] Delete persists
-   [ ] Relationships and foreign keys behave as expected
-   [ ] Audit fields are set
-   [ ] Constraints and transaction behaviour are tested
-   [ ] Each test has isolated data

------------------------------------------------------------------------

# Part C --- API integration testing with WebApplicationFactory

## 13. What API integration tests verify

API integration tests exercise the ASP.NET Core application through an
in-memory test server.

They can verify:

-   Endpoint routing and HTTP methods
-   Controller actions or Minimal API endpoints
-   Model binding and JSON serialization
-   Validation and error responses
-   Middleware and exception handling
-   Authentication and authorization
-   MediatR handlers and real repositories
-   Database persistence through the configured test provider

These are HTTP-level integration tests, not browser-based end-to-end
tests.

## 14. Make Program accessible to WebApplicationFactory

In the Web API project's `Program.cs`, expose the top-level `Program`
type:

``` csharp
var builder = WebApplication.CreateBuilder(args);

// Register controllers, application services,
// infrastructure services, authentication, etc.

var app = builder.Build();

// Configure middleware and endpoints.

app.MapControllers();

app.Run();

public partial class Program { }
```

The `public partial class Program` declaration allows the test assembly
to reference the application's entry point.

Do not create a second application startup path for tests. The factory
should boot the same application and replace only the dependencies that
need to differ.

## 15. Example Category controller

``` csharp
[ApiController]
[Route("api/[controller]")]
public class CategoryController : ControllerBase
{
    private readonly IMediator _mediator;

    public CategoryController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpGet("all")]
    public async Task<ActionResult<List<CategoryListVm>>> GetAll()
    {
        var result = await _mediator.Send(new GetCategoriesListQuery());
        return Ok(result);
    }

    [HttpPost]
    public async Task<ActionResult<int>> Create(
        CreateCategoryCommand command)
    {
        var id = await _mediator.Send(command);
        return Ok(id);
    }
}
```

Endpoints used below:

``` text
GET  /api/category/all
POST /api/category
```

The controller should use the actual application's registered MediatR
handlers and persistence services.

## 16. Configure the test WebApplicationFactory

The factory must:

1.  Set the environment to `Testing`.
2.  Remove the production DbContext registration.
3.  Register a unique SQLite database.
4.  Apply the correct SQLite migrations.
5.  Seed deterministic test data.
6.  Clean up the temporary database when disposed.

Example factory:

``` csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Hosting;

public sealed class CustomWebApplicationFactory
    : WebApplicationFactory<Program>
{
    private readonly string _databasePath = Path.Combine(
        Path.GetTempPath(),
        $"CategoryApiTest_{Guid.NewGuid():N}.db");

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");

        builder.ConfigureServices(services =>
        {
            // Remove the application's existing DbContext registrations.
            services.RemoveAll<CategoryManagementDbContext>();
            services.RemoveAll<DbContextOptions<CategoryManagementDbContext>>();

            services.AddDbContext<CategoryManagementDbContext>(options =>
                options.UseSqlite(
                    $"Data Source={_databasePath}",
                    sqlite => sqlite.MigrationsAssembly(
                        typeof(SqliteMigrationMarker).Assembly.FullName)));
        });
    }

    protected override IHost CreateHost(IHostBuilder builder)
    {
        var host = base.CreateHost(builder);

        using var scope = host.Services.CreateScope();

        var db = scope.ServiceProvider
            .GetRequiredService<CategoryManagementDbContext>();

        db.Database.Migrate();

        SeedDatabase(db);

        return host;
    }

    private static void SeedDatabase(CategoryManagementDbContext db)
    {
        if (db.Categories.Any())
            return;

        db.Categories.AddRange(
            new Category
            {
                Name = "Programming",
                Description = "Programming category"
            },
            new Category
            {
                Name = "Database",
                Description = "Database category"
            },
            new Category
            {
                Name = "Architecture",
                Description = "Architecture category"
            },
            new Category
            {
                Name = "DevOps",
                Description = "DevOps category"
            });

        db.SaveChanges();
    }

    protected override void Dispose(bool disposing)
    {
        base.Dispose(disposing);

        if (disposing && File.Exists(_databasePath))
            File.Delete(_databasePath);
    }
}
```

Replace `SqliteMigrationMarker` with a type in the assembly containing
the SQLite migrations.

### Important factory notes

-   The application must register the same `CategoryManagementDbContext`
    type that the factory removes and replaces.
-   If the application uses `AddDbContextPool`, custom factories, or
    additional DbContext registrations, inspect and remove all relevant
    registrations. A plain `RemoveAll` for the context and options may
    not remove every custom registration.
-   Ensure the factory uses the same SQLite migration assembly that
    generated the migrations.
-   `CreateHost` is used here to migrate and seed after the host has
    been built. A relational database file can be opened by separate
    contexts; dispose scopes and contexts before deleting the file.
-   If the application uses hosted services that access the database
    during startup, ensure the test database is configured before those
    services run.
-   If the app has startup seeding, avoid running both startup seeding
    and factory seeding unless that is intentional.

## 17. Test GET endpoint

``` csharp
using System.Net;
using System.Net.Http.Json;
using Shouldly;
using Xunit;

public class CategoryControllerTests
    : IClassFixture<CustomWebApplicationFactory>
{
    private readonly HttpClient _client;

    public CategoryControllerTests(CustomWebApplicationFactory factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task GetAll_ReturnsOkAndCategories()
    {
        // Act
        var response = await _client.GetAsync("/api/category/all");

        // Assert
        response.StatusCode.ShouldBe(HttpStatusCode.OK);

        var categories = await response.Content
            .ReadFromJsonAsync<List<CategoryListVm>>();

        categories.ShouldNotBeNull();
        categories.ShouldBeOfType<List<CategoryListVm>>();
        categories.Count.ShouldBe(4);
        categories.ShouldContain(x => x.Name == "Programming");
    }
}
```

`CreateClient()` starts the test host as needed. Requests are handled by
the ASP.NET Core test server; no external IIS or Kestrel instance is
required.

## 18. Test POST endpoint and persistence

``` csharp
[Fact]
public async Task Create_PersistsCategoryAndReturnsId()
{
    // Arrange
    var request = new
    {
        Name = "Integration Testing",
        Description = "API integration test"
    };

    // Act
    var response = await _client.PostAsJsonAsync(
        "/api/category",
        request);

    // Assert
    response.StatusCode.ShouldBe(HttpStatusCode.OK);

    var id = await response.Content.ReadFromJsonAsync<int>();
    id.ShouldBeGreaterThan(0);

    var getResponse = await _client.GetAsync("/api/category/all");
    getResponse.EnsureSuccessStatusCode();

    var categories = await getResponse.Content
        .ReadFromJsonAsync<List<CategoryListVm>>();

    categories.ShouldNotBeNull();
    categories.ShouldContain(x =>
        x.Name == "Integration Testing" &&
        x.Description == "API integration test");
}
```

This verifies the HTTP request, model binding, controller, MediatR
handler, repository, EF Core persistence, and subsequent read through
the API.

If your POST action returns `CreatedAtAction` or `CreatedAtRoute`,
assert `201 Created` and the `Location` header instead of expecting
`200 OK`. The test should reflect the API's intended HTTP contract.

## 19. Test isolation: do not share mutable data accidentally

`IClassFixture<CustomWebApplicationFactory>` shares one factory instance
across all tests in that test class. That means the tests can share the
same database and its mutations.

Choose a deliberate strategy:

**Option A --- One factory/database per test**

Create and dispose a new factory inside each test. This provides
straightforward isolation, but application startup and migrations run
more often.

``` csharp
[Fact]
public async Task GetAll_ReturnsCategories()
{
    using var factory = new CustomWebApplicationFactory();
    using var client = factory.CreateClient();

    var response = await client.GetAsync("/api/category/all");

    response.StatusCode.ShouldBe(HttpStatusCode.OK);
}
```

**Option B --- Shared factory with database reset**

Use a shared factory for speed, but reset or recreate the database
before each test. A library such as Respawn can help with database
cleanup when configured for the provider and schema.

**Option C --- xUnit collection fixture**

Use a collection fixture when multiple test classes intentionally share
one host. Coordinate data cleanup and avoid parallel tests mutating the
same database.

For tests that create or modify records, isolated databases are usually
the simplest reliable starting point.

------------------------------------------------------------------------

## 20. Additional API scenarios to cover

  -----------------------------------------------------------------------
  Area                    Scenario                Expected result
  ----------------------- ----------------------- -----------------------
  GET                     Retrieve all categories `200 OK`, expected JSON

  GET                     Retrieve unknown ID     `404 Not Found`

  POST                    Valid request           API's documented
                                                  success status and
                                                  persisted record

  POST                    Invalid model           `400 Bad Request` when
                                                  validation is
                                                  configured

  PUT                     Update existing         API's documented
                          category                success status and
                                                  persisted changes

  DELETE                  Delete existing         API's documented
                          category                success status and
                                                  record removed

  Authentication          No token for protected  `401 Unauthorized`
                          endpoint                

  Authorization           Authenticated user      `403 Forbidden`
                          lacks permission        

  Error handling          Unexpected exception    Consistent
                                                  `ProblemDetails`
                                                  response
  -----------------------------------------------------------------------

For every endpoint, test the public HTTP contract: status code, response
body, headers, validation errors, and relevant persistence effects.

------------------------------------------------------------------------

# Part D --- Run tests locally and in CI

## 21. Run all tests

From the solution root:

``` powershell
dotnet restore
dotnet build --no-restore

dotnet test
```

Run a specific project:

``` powershell
dotnet test tests/CategoryManagement.UnitTests
dotnet test tests/CategoryManagement.Persistence.IntegrationTests
dotnet test tests/CategoryManagement.Api.IntegrationTests
```

Run a specific test by name:

``` powershell
dotnet test --filter "FullyQualifiedName~GetAll_ReturnsOkAndCategories"
```

Show detailed test output:

``` powershell
dotnet test --logger "console;verbosity=detailed"
```

## 22. Code coverage

Install Coverlet collector in each test project, or centralize the
package reference:

``` powershell
dotnet add tests/CategoryManagement.UnitTests package coverlet.collector
dotnet add tests/CategoryManagement.Persistence.IntegrationTests package coverlet.collector
dotnet add tests/CategoryManagement.Api.IntegrationTests package coverlet.collector
```

Run:

``` powershell
dotnet test --collect:"XPlat Code Coverage"
```

Coverage is a signal, not a quality target by itself. Prioritize
meaningful assertions and business-critical scenarios over maximizing
the percentage.

## 23. Example CI sequence

A basic CI pipeline can run:

``` powershell
dotnet restore
dotnet build --no-restore

dotnet test tests/CategoryManagement.UnitTests --no-build
dotnet test tests/CategoryManagement.Persistence.IntegrationTests --no-build
dotnet test tests/CategoryManagement.Api.IntegrationTests --no-build
```

For SQL Server-specific integration tests, provision a disposable SQL
Server instance in CI (for example, with Testcontainers) and run those
tests separately. Do not point CI tests at a shared production or
developer database.

------------------------------------------------------------------------

# Part E --- Practical guidance for a real application

## 24. Suggested test priorities

For a booking, subscription, attendee, and payment system, prioritize:

  -----------------------------------------------------------------------------
  Feature           Unit tests        Persistence tests      API tests
  ----------------- ----------------- ---------------------- ------------------
  Booking           Rules and edge    Related records and    Request/response
  eligibility       cases             constraints            and validation

  Dynamic pricing   Price             Pricing configuration  Price endpoint
                    calculations      persistence            contract

  Session capacity  Capacity rules    Concurrent/persisted   Booking response
                                      booking state          

  Attendee status   Allowed state     Status persistence     Status update
                    transitions                              endpoint

  Subscription      Calculation and   Subscription and audit Create/cancel API
                    cancellation      updates                
                    rules                                    

  Payment plan      Amount and        Transactions and       Payment API
                    schedule rules    payment records        contract

  Member transfer   Transfer rules    Relationships and      Transfer endpoint
                                      audit trail            

  Member merge      Merge rules       Duplicate handling and Merge endpoint
                                      transaction            
  -----------------------------------------------------------------------------

Payment and booking operations often need transaction, concurrency,
idempotency, and rollback tests. These are especially important to test
against the production database provider.

## 25. Common mistakes to avoid

-   Using EF Core InMemory when you need to test relational behaviour or
    migrations.
-   Applying SQL Server migrations to SQLite without provider-specific
    migration support.
-   Calling `EnsureCreated()` when the test is supposed to verify
    migrations.
-   Mocking controllers, handlers, or repositories in a test intended to
    exercise the full API pipeline.
-   Sharing mutable test data between parallel tests.
-   Assuming SQLite proves SQL Server-specific behaviour.
-   Forgetting to dispose contexts and connections before deleting a
    temporary database file.
-   Testing only status codes while ignoring response payloads and
    persistence.
-   Using production credentials, production data, or a shared
    production database in tests.
-   Treating high code coverage as proof that the application is
    correct.

------------------------------------------------------------------------

## 26. Final checklist

### Unit tests

-   [ ] Query handlers tested
-   [ ] Command handlers tested
-   [ ] Business rules and edge cases tested
-   [ ] Validation tested
-   [ ] Mock interactions verified where relevant

### Persistence integration tests

-   [ ] SQLite test database is isolated
-   [ ] Correct provider-specific migrations are applied
-   [ ] CRUD operations tested
-   [ ] Relationships and constraints tested
-   [ ] Audit fields tested
-   [ ] Transaction and rollback behaviour tested where relevant
-   [ ] Temporary database is cleaned up

### API integration tests

-   [ ] `public partial class Program` is available
-   [ ] `WebApplicationFactory<Program>` starts the application
-   [ ] Testing environment is configured
-   [ ] Production DbContext registration is replaced
-   [ ] Test database migrations and seed data are applied
-   [ ] GET, POST, PUT, and DELETE contracts are tested
-   [ ] Validation and error responses are tested
-   [ ] Authentication and authorization are tested
-   [ ] Test isolation and cleanup are reliable

------------------------------------------------------------------------

## Summary

Use each test layer for the question it answers:

-   **Unit test:** Does this handler or business rule behave correctly?
-   **Persistence integration test:** Does EF Core persist and retrieve
    data correctly using the configured relational provider?
-   **API integration test:** Does an HTTP request travel through the
    ASP.NET Core application and produce the correct response and side
    effects?

Start with fast unit tests, add persistence tests for database
behaviour, and use `WebApplicationFactory` for API-level tests. For
provider-specific behaviour, test against the same database engine used
in production.
