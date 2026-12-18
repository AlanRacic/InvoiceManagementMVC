# InvoiceManagementMVC

### ASP.NET Core MVC invoice management application with EF Core Database-First, SQL Server and invoice calculations

InvoiceManagementMVC is a .NET 10 application for managing invoices and calculating totals from related invoice items.

The application uses Entity Framework Core Database-First to work with an existing SQL Server schema. Custom invoice calculations are implemented through C# partial classes, keeping business logic separate from scaffolded entity definitions.

The project covers relational data access, asynchronous CRUD operations, eager loading, referential integrity and Razor-based presentation.

---

## Engineering Highlights

| Area | Implementation |
|---|---|
| Database integration | EF Core Database-First and SQL Server reverse engineering |
| Data modeling | One-to-many relationship between invoices and invoice items |
| Business logic | Line item calculations and invoice totals using C# partial classes |
| Data access | Asynchronous EF Core queries and LINQ |
| Query optimization | Eager loading and `AsNoTracking()` for read-only queries |
| Referential integrity | Explicit removal of dependent records before invoice deletion |
| Configuration | Connection string management through ASP.NET Core configuration |
| User interface | ASP.NET Core MVC, Razor views and Bootstrap |

---

## Application Architecture

The application follows the ASP.NET Core MVC pattern with dependency injection and a Database-First persistence model.

| Component | Responsibility |
|---|---|
| InvoicesController | Invoice CRUD operations and data retrieval |
| InvoicesContext | EF Core database access and entity mapping |
| Invoice | Invoice number, issue date and associated items |
| InvoiceItem | Individual line item details |
| Extensions.cs | Custom invoice and line item calculations |
| Razor Views | Invoice presentation and form-based interactions |
| SQL Server | Relational data persistence |

The database context is registered through ASP.NET Core dependency injection and supplied to the controller through constructor injection.

[View application configuration](InvoiceManagementMVC/Program.cs) · [View invoice controller](InvoiceManagementMVC/Controllers/InvoicesController.cs)

---

## Database-First Implementation

The application works with an existing relational database schema using Entity Framework Core Database-First.

The scaffolded models and database context represent the SQL Server tables, column types, primary keys, foreign keys and navigation properties.

Custom calculation logic is maintained in a separate partial-class file. This allows the scaffolded entity definitions to be regenerated without overwriting the calculation methods.

| File | Purpose |
|---|---|
| [InvoicesContext.cs](InvoiceManagementMVC/Models/InvoicesContext.cs) | Database context and entity configuration |
| [Invoice.cs](InvoiceManagementMVC/Models/Invoice.cs) | Scaffolded invoice entity |
| [InvoiceItem.cs](InvoiceManagementMVC/Models/InvoiceItem.cs) | Scaffolded invoice item entity |
| [Extensions.cs](InvoiceManagementMVC/Models/Extensions.cs) | Developer-defined calculation logic |

---

## Relational Data Model

The database contains two related tables.

### Invoices

| Column | SQL Server type | Purpose |
|---|---|---|
| `InvoiceNumber` | `int IDENTITY` | Primary key |
| `DateOfIssue` | `datetime` | Invoice issue date |

### InvoiceItem

| Column | SQL Server type | Purpose |
|---|---|---|
| `ID` | `int IDENTITY` | Primary key |
| `InvoiceNumber` | `int` | Foreign key referencing the invoice |
| `Title` | `nvarchar(255)` | Item description |
| `Quantity` | `decimal(10,2)` | Item quantity |
| `Price` | `decimal(10,2)` | Unit price |

Each invoice can contain multiple invoice items. Every invoice item references its parent invoice through `InvoiceNumber`.

The database setup script preserves this relationship through a SQL Server foreign key constraint.

[View database setup script](database/setup.sql)

---

## Invoice Workflows

The MVC interface supports the following operations.

| Operation | Functionality |
|---|---|
| Index | Display invoices and calculated totals |
| Create | Create an invoice with an issue date |
| Details | View invoice information |
| Edit | Update an existing invoice |
| Delete | Remove an invoice and its associated items |

The application opens directly to the invoice overview.

Form submissions that modify invoice data use HTTP POST requests with anti-forgery validation.

Invoice items are stored as related database records and are used to calculate invoice totals. The current interface manages invoice headers, while individual line items can be populated through SQL Server.

[View invoice workflows](InvoiceManagementMVC/Controllers/InvoicesController.cs) · [View Razor implementation](InvoiceManagementMVC/Views/Invoices)

---

## Data Loading and Query Optimization

The invoice overview retrieves invoices together with their related items using an asynchronous EF Core query.

```csharp
var invoices = await _context.Invoices
    .Include(invoice => invoice.InvoiceItems)
    .AsNoTracking()
    .ToListAsync();
```

- `Include()` eagerly loads related invoice items required for total calculations.
- `AsNoTracking()` avoids unnecessary entity tracking for read-only presentation.
- `ToListAsync()` executes the database query asynchronously.

Eager loading makes the related items available for calculation without issuing a separate database query for each invoice.

[View invoice overview](InvoiceManagementMVC/Views/Invoices/Index.cshtml)

---

## Business Logic with Partial Classes

Invoice calculations are implemented through partial classes in `Extensions.cs`.

### Line item calculation

Each invoice item calculates its total by multiplying the quantity by the unit price.

```csharp
public decimal? ItemTotal()
{
    return Quantity * Price;
}
```

### Invoice total calculation

The invoice aggregates the calculated amounts of its associated items.

```csharp
public decimal? Total()
{
    decimal? total = 0;

    foreach (var item in InvoiceItems)
    {
        total += item.ItemTotal();
    }

    return total;
}
```

### Calculation example

| Item | Quantity | Unit price | Line total |
|---|---:|---:|---:|
| Consulting services | 2 | €150.00 | €300.00 |
| Technical support | 3 | €80.00 | €240.00 |
| Documentation | 1 | €60.00 | €60.00 |
| **Invoice total** | | | **€600.00** |

The calculations use decimal arithmetic and preserve the nullable numeric types defined by the database schema.

An invoice without items returns zero. If an item has a missing quantity or price, its line total and the resulting invoice total are null.

[View calculation implementation](InvoiceManagementMVC/Models/Extensions.cs)

---

## Referential Integrity

The database defines a foreign key between invoice items and invoices without database-level cascade deletion.

When an invoice is deleted, the controller loads its associated items and explicitly removes the dependent records.

```csharp
_context.InvoiceItems.RemoveRange(invoice.InvoiceItems);
_context.Invoices.Remove(invoice);

await _context.SaveChangesAsync();
```

Both changes are submitted through a single `SaveChangesAsync()` call.

This approach preserves the existing database relationship while allowing invoices with associated items to be deleted through the MVC interface.

---

## Configuration

The SQL Server connection string is configured in `InvoiceManagementMVC/appsettings.json` using the `ConnectionStrings:InvoicesDB` configuration key.

The default development configuration uses:

| Setting | Value |
|---|---|
| SQL Server instance | `.\SQLEXPRESS` |
| Database | `invoices` |
| Authentication | Windows Integrated Security |

The connection string is retrieved during application startup and supplied to `InvoicesContext` through `DbContextOptions`.

Database connection settings remain separate from the scaffolded context implementation.

---

## Running Locally

### Prerequisites

- .NET 10 SDK
- SQL Server or SQL Server Express
- SQL Server Management Studio or another compatible SQL client
- Visual Studio 2026 or another compatible development environment (optional)

### 1. Clone the repository

```bash
git clone https://github.com/AlanRacic/InvoiceManagementMVC.git
cd InvoiceManagementMVC
```

### 2. Create the database

Open [database/setup.sql](database/setup.sql) in SQL Server Management Studio and execute it against your local development SQL Server instance.

The script creates the following objects if they do not already exist:

- `invoices` database
- `dbo.Invoices` table
- `dbo.InvoiceItem` table
- Primary keys and the invoice-item foreign key relationship

The database schema is provided through the SQL setup script. EF Core migrations are not required.

### 3. Configure the connection string

Review the `InvoicesDB` connection string in `InvoiceManagementMVC/appsettings.json` and adjust it to match your local SQL Server instance.

### 4. Add sample invoice data (optional)

To explore invoice calculations, execute the following SQL example against the local development database after running the setup script.

```sql
USE [invoices];
GO

DECLARE @InvoiceNumber int;

INSERT INTO dbo.Invoices (DateOfIssue)
VALUES ('20261201');

SET @InvoiceNumber = CONVERT(int, SCOPE_IDENTITY());

INSERT INTO dbo.InvoiceItem
    (InvoiceNumber, Title, Quantity, Price)
VALUES
    (@InvoiceNumber, N'Consulting services', 2, 150.00),
    (@InvoiceNumber, N'Technical support', 3, 80.00),
    (@InvoiceNumber, N'Documentation', 1, 60.00);
GO
```

This example creates one invoice with three associated items and an expected total of **€600.00**.

Each execution inserts a new sample invoice.

### 5. Restore dependencies

```bash
dotnet restore
```

### 6. Run the application

```bash
dotnet run --project InvoiceManagementMVC --launch-profile https
```

Default development addresses:

| Protocol | Address |
|---|---|
| HTTPS | `https://localhost:7197` |
| HTTP | `http://localhost:5012` |

### 7. Explore the application

1. Open the invoice overview in your browser.
2. Verify the calculated total if you inserted the sample data.
3. Create a new invoice.
4. Edit its issue date.
5. View the invoice details.
6. Delete the invoice when finished.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Language | C# |
| Framework | .NET 10, ASP.NET Core MVC |
| Data access | Entity Framework Core, LINQ |
| Database | SQL Server |
| Database integration | Database-First, reverse engineering, EF Core scaffolding |
| Business logic | Partial classes, decimal arithmetic |
| Presentation | Razor, Bootstrap |

---

## Design Scope

InvoiceManagementMVC focuses on integrating an existing relational database with an ASP.NET Core MVC application.

The implementation demonstrates how scaffolded EF Core entities can be extended with custom business logic while preserving the original persistence model.

The application covers invoice header management, related-data retrieval, calculated totals and explicit handling of dependent records.

---

## License

This project is licensed under the [MIT License](LICENSE).
