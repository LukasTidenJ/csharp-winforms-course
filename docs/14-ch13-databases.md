# 14 — Ch 13: Databases and SQL

> **Read first:** this file — the docs are your textbook. No book reading is required.
> **Then do:** 45–60 min. Create the LocalDB table, bind it to a `DataGridView`, edit a price, save, and restart to prove it persisted.
> **Optional book:** Ch 13 §13.1–13.7 (pp. 809–884). §13.3–13.6 are .NET Framework designer walkthroughs; read them for the concepts, then use the .NET 8+ code path below. §13.7 is the SQL you must be able to read.
> **Time:** 1 h reading + 1 h doing. Only **one** exam question comes from Ch 13–15, but Lab 5's stretch goal and the "real program" feeling live here.
> **You are done when:** you can create a LocalDB database, show a table in a `DataGridView` from code, save a grid edit, and write a `SELECT … WHERE … ORDER BY` by hand.

---

## Chapter summary — read this first

This chapter stores data in a real database instead of a text file. If you remember one thing: **SQL asks for rows; your C# code displays them.**

- A **DBMS** manages tables, keys, indexes, and concurrent users.
- A **table** is one kind of thing; a **row** is one record; a **column** is one field.
- A **primary key** uniquely identifies a row; a **foreign key** points to another table.
- **SQL `SELECT`** reads: `SELECT columns FROM table WHERE condition ORDER BY column`.
- **SQL strings** use single quotes: `WHERE Name = 'Kaffe'`.
- **LocalDB** is a small SQL Server for your machine; connect with `Microsoft.Data.SqlClient`.
- A **`DataTable`** holds rows in memory; a **`DataGridView`** displays them.
- **Save** edits with `SqlDataAdapter` + `SqlCommandBuilder` + `Update`.
- The book's **DataSet designer/LINQ to SQL** is .NET Framework-only; modern .NET uses ADO.NET or EF Core.

Read the concept sections first. Then use the **Roadmap** as your checklist; this is the one chapter where the reading and the doing are interleaved.

---

## Why a DBMS

| Files (`docs/06`/`docs/08`) | DBMS |
|---|---|
| You write every byte; you parse every line | The DBMS stores, indexes, searches |
| Whole file rewritten to change one record | Row-level insert/update/delete |
| No concurrent users | Transactions, locking |
| No types, no constraints | Typed columns, keys, constraints |
| Fine for < a few thousand rows | Designed for millions |

Layers: **your WinForms app → .NET data provider (`Microsoft.Data.SqlClient`) → DBMS (SQL Server LocalDB) → database**. Your code sends SQL/commands; the DBMS does the work and returns rows. You never manipulate the database file directly.

---

## Tables, rows, columns

- A **table** is one kind of thing (`Products`, `Customers`). A **row** is one record. A **column** is one field with a type.
- **Primary key**: column(s) that uniquely identify a row. Usually an `int` `Id` with `IDENTITY` (auto-increment).
- **Foreign key**: a column that references another table's primary key (`Order.CustomerId → Customer.Id`). This is the relational version of aggregation.
- Common SQL Server types: `int`, `decimal(18,2)`, `nvarchar(50)`, `nvarchar(max)`, `bit`, `datetime`, `uniqueidentifier`.

```text
Products
Id (PK, int, identity) | Name (nvarchar(50)) | Price (decimal(18,2)) | Stock (int)
1                      | Kaffe               | 49.90                 | 10
2                      | Te                  | 39.90                 | 25
```

Design rule for this course: one table per class, one column per property, one row per object. `Product.Id` ↔ `Id`, `Product.Name` ↔ `Name`.

## Roadmap — what you will build

Do not start here. This is the whole job, in order; read the concepts first, then come back and follow the steps using the detailed sections named in brackets. Stop when the grid shows the three rows.

1. **Create the database** — install SQL Server Express LocalDB, open **SQL Server Object Explorer**, and create `Store` with the `Products` table. [§ Create the database]
2. **Add three rows** with the `INSERT` statements in the same section. Run `SELECT * FROM Products;` and see them.
3. **Add the package** — right-click the project → **Manage NuGet Packages** → install `Microsoft.Data.SqlClient`. [§ Add the data provider]
4. **Show the table** — add a `DataGridView`, a Load handler, and `LoadProducts()` using `SqlConnection` + `SqlCommand` + `DataTable`. [§ Show a table in a DataGridView]
5. **Save an edit** — change a price in the grid, click Save, close the app, reopen it. The new price must still be there. If it is, you have done the whole chapter's practical part.

> **If it fights you:** the database is the one place where the book's clicks do **not** match yours. Follow the .NET 8+ code in this file, not the book's DataSet designer.

---

## Create the database (do this once)

You need **SQL Server Express LocalDB**. It normally comes with Visual Studio's data tools; if `(localdb)\MSSQLLocalDB` is missing from **SQL Server Object Explorer**, open the Visual Studio Installer → **Individual components** → install **SQL Server Express LocalDB** (or add the **Data storage and processing** workload).

1. **View → SQL Server Object Explorer**.
2. Expand `(localdb)\MSSQLLocalDB` → right-click **Databases** → **Add New Database** → name it `Store`.
3. Right-click `Store` → **New Query**. Paste and run (▶ or Ctrl+Shift+E):

```sql
CREATE TABLE Products
(
    Id    INT IDENTITY(1,1) PRIMARY KEY,
    Name  NVARCHAR(50)  NOT NULL,
    Price DECIMAL(18,2) NOT NULL,
    Stock INT           NOT NULL
);

INSERT INTO Products (Name, Price, Stock) VALUES
('Kaffe', 49.90, 10),
('Te',    39.90, 25),
('Kaka',  19.90, 40);
```

SQL always uses a **decimal point**, never a comma, regardless of the Windows language. A Swedish user types `49,90` into the app; you parse that to `decimal` in C# and the database stores `49.90`. `CultureInfo.InvariantCulture` (docs/04) is how you write that value to SQL or a CSV.

4. Refresh the tree: `Store` → **Tables** → `dbo.Products`. Right-click → **View Data** to confirm the three rows.

The database lives inside LocalDB, not in `bin\Debug`. There is **no file to copy** and no “Copy if newer” setting — edits persist until you drop the table.

**Connection string** (used in the code below):

```text
Data Source=(LocalDB)\MSSQLLocalDB;Initial Catalog=Store;Integrated Security=True;TrustServerCertificate=True
```

---

## Add the data provider

In Visual Studio: **Project → Manage NuGet Packages → Browse** → search **`Microsoft.Data.SqlClient`** → **Install** (accept the license). This is the modern SQL Server driver for .NET 8.

Then add the usings at the top of `Form1.cs`:

```csharp
using Microsoft.Data.SqlClient;
using System.Data;
```

---

## Show a table in a `DataGridView` — the .NET 8+ way

Put a `DataGridView` named `dgvProducts` on the form. Then:

```csharp
private readonly string _connectionString =
    @"Data Source=(LocalDB)\MSSQLLocalDB;Initial Catalog=Store;Integrated Security=True;TrustServerCertificate=True";

private DataTable LoadProducts()
{
    DataTable table = new DataTable();

    using (SqlConnection connection = new SqlConnection(_connectionString))
    using (SqlCommand command = new SqlCommand(
        "SELECT Id, Name, Price, Stock FROM Products ORDER BY Name", connection))
    {
        connection.Open();
        table.Load(command.ExecuteReader());
    }

    return table;
}

private void Form1_Load(object sender, EventArgs e)
{
    dgvProducts.DataSource = LoadProducts();
    dgvProducts.Columns["Id"].ReadOnly = true;
    dgvProducts.Columns["Price"].DefaultCellStyle.Format = "C2";
}
```

What each piece does:

- **`SqlConnection`** opens the connection. `using` closes it even if something throws.
- **`SqlCommand`** carries the SQL text.
- **`ExecuteReader()`** returns rows; **`DataTable.Load(...)`** copies them into an in-memory table.
- **`DataGridView.DataSource = table`** binds the grid. The grid displays the table's columns; it does not talk to the database directly.
- Mark `Id` read-only: the database generates it with `IDENTITY`.

### Saving edits

The grid edits the **`DataTable`** in memory. Nothing reaches the database until you call `Update`:

```csharp
private void btnSave_Click(object sender, EventArgs e)
{
    DataTable table = (DataTable)dgvProducts.DataSource;

    using (SqlDataAdapter adapter = new SqlDataAdapter(
        "SELECT Id, Name, Price, Stock FROM Products", _connectionString))
    using (SqlCommandBuilder builder = new SqlCommandBuilder(adapter))
    {
        adapter.Update(table);
    }

    MessageBox.Show("Sparat.");
}
```

- **`SqlDataAdapter`** knows how to read and write a table.
- **`SqlCommandBuilder`** generates the `INSERT`/`UPDATE`/`DELETE` statements from the `SELECT`. It needs a **primary key**; without one, `Update` throws `InvalidOperationException`.
- **`adapter.Update(table)`** writes only the rows whose state changed (`Added`, `Modified`, `Deleted`).

This is the .NET 8+ replacement for the book's `tableAdapterManager.UpdateAll(...)`.

### Details view and data-bound controls

The book's details view (§13.5) and ComboBox binding (§13.6) still exist as concepts, but the drag-and-drop designers are .NET Framework-only. If you need them in Lab 5, bind the same `DataTable` to a second `DataGridView`, or set:

```csharp
cboCategory.DataSource = categoryTable;
cboCategory.DisplayMember = "Name";
cboCategory.ValueMember = "Id";
```

The idea is the same: **one in-memory table, several controls bound to it**.

---

## SQL `SELECT` — the part you hand-write

```sql
-- all columns, all rows
SELECT * FROM Products;

-- chosen columns
SELECT Name, Price FROM Products;

-- filter: text in single quotes, numbers bare
SELECT Name, Price FROM Products WHERE Price > 40;

-- combine
SELECT Name, Price FROM Products
WHERE Price > 40 AND Stock > 0;

-- pattern: % = any sequence, _ = one character
SELECT * FROM Products WHERE Name LIKE 'K%';

-- sort (ASC default, DESC reverse)
SELECT Name, Price FROM Products ORDER BY Price DESC;

-- count, sum, average
SELECT COUNT(*) FROM Products;
SELECT AVG(Price) FROM Products;

-- top N
SELECT TOP 5 Name, Price FROM Products ORDER BY Price DESC;

-- join: products with their category name
SELECT p.Name, c.Name AS Category
FROM Products p
INNER JOIN Categories c ON p.CategoryId = c.Id
ORDER BY p.Name;
```

Rules that matter in the exam:

- **Strings in single quotes**, identifiers bare, numbers bare. `WHERE Name = "Kaffe"` is wrong in SQL Server (double quotes are identifiers).
- `=` is comparison, not assignment. `<>` or `!=` is not equal.
- `AND` binds tighter than `OR` — parenthesise mixed conditions.
- `NULL` needs `IS NULL` / `IS NOT NULL`, never `= NULL` (that is never true).
- `ORDER BY` comes after `WHERE`; `SELECT` → `FROM` → `WHERE` → `ORDER BY`.
- `SELECT *` is fine for learning, poor practice in code: name the columns you need.
- A trailing semicolon is optional but tidy.
- SQL is **not** C#: no `==`, no `&&`, no string interpolation. Building SQL by concatenating user input is SQL injection — use `SqlParameter`:

```csharp
command.CommandText = "SELECT * FROM Products WHERE Name = @name";
command.Parameters.AddWithValue("@name", txtName.Text);
```

**LINQ to SQL** (§13.7's last pages) lets you write `from p in db.Products where p.Price > 40 select p` in C#. It requires the **.NET Framework** O/R designer, which is not available on .NET 8+. The modern equivalent is **Entity Framework Core**, which this course does not require. For the exam, know that LINQ to SQL is an **ORM**: it maps tables to classes and rows to objects, and translates LINQ into SQL. The book uses LINQ to SQL; on .NET 8+ you would use EF Core.

---

## Traps

1. **Following the book's Ch 13 designer steps on .NET 8+.** The DataSet/TableAdapter designer is .NET Framework-only. Use the ADO.NET code above.
2. **Forgetting `Microsoft.Data.SqlClient`.** `SqlConnection` is not in the base library; install the NuGet package.
3. **Saving the grid but not the database.** Editing cells changes the `DataTable`; call `adapter.Update(table)` to persist.
4. **`SqlCommandBuilder` without a primary key** → `InvalidOperationException` on `Update`.
5. **Editing the primary key** in the grid → duplicate/identity errors. Make `Id` read-only.
6. **Double quotes around strings in SQL** → “Invalid column name 'Kaffe'”.
7. **`= NULL`** → no rows. Use `IS NULL`.
8. **`AND`/`OR` without parentheses** → wrong rows, no error.
9. **`SELECT *` in lab code** when the schema changes → column-order surprises; name columns.
10. **String concatenation into SQL** → injection; use parameters.
11. **Binding the grid before loading** → empty grid; load in `Load`, then set `DataSource`.
12. **Assuming `DataGridView.Rows[i].Cells[j].Value` is an `int`** — it is `object`; `Convert.ToInt32(...)`.
13. **Opening a connection and not closing it** — use `using` for `SqlConnection`, `SqlCommand`, `SqlDataAdapter`.
14. **LocalDB not installed** → “A network-related or instance-specific error”. Install SQL Server Express LocalDB from the VS installer.
15. **Database name mismatch** — `Initial Catalog=Store` must match the database you created in SQL Server Object Explorer.

---

## Swedish exam words

| Svenska | English | Note |
|---|---|---|
| databas | database | |
| databashanteringssystem, DBMS | database management system | |
| tabell | table | |
| rad | row | record |
| kolumn | column | field |
| primärnyckel | primary key | unique id |
| främmande nyckel | foreign key | reference |
| fråga | query | |
| sats | statement | |
| villkor | condition | `WHERE` |
| sortera | sort | `ORDER BY` |
| stigande / fallande | ascending / descending | `ASC` / `DESC` |
| sammanfoga | join | `INNER JOIN` |
| databunden | data-bound | controls |
| anslutningssträng | connection string | |
| uppdatera | update | |
| infoga | insert | |
| radera | delete | |
| objektrelationell mappning, ORM | ORM | LINQ to SQL / EF Core |

---

## Exercise — build it yourself

Do this after the code above runs. It is the minimum Lab 5 database stretch and the exam's DB questions in practice.

1. **Create** the `Store` database and `Products` table exactly as above; insert three rows.
2. **Show** the table in `dgvProducts` with `LoadProducts()`; confirm the three rows appear.
3. **Edit** a price in the grid, click **Spara**, close the app, reopen it. The new price must still be there. If it is not, you skipped `adapter.Update(table)`.
4. **Search:** add `txtSearch`, a `Text` box, and a **Sök** button. Load only rows whose `Name` contains the text:
   ```csharp
   command.CommandText = "SELECT * FROM Products WHERE Name LIKE @name ORDER BY Name";
   command.Parameters.AddWithValue("@name", "%" + txtSearch.Text + "%");
   ```
   Rebind the grid to the new `DataTable`. Test `K`, `ka`, and an empty box.
5. **Raise prices:** add a button that runs `UPDATE Products SET Price = Price * 1.10`; reload and verify.
6. **Break it:** comment out `adapter.Update(table)`, edit a row, click Spara, restart. Explain in one sentence why the edit vanished.
7. **SQL drill:** write these by hand, then run them in SQL Server Object Explorer:
   - all products under 50, cheapest first
   - the two most expensive products
   - number of products and average price
   - products whose name starts with `K`

**Done when:** the grid survives a restart, search filters correctly, and you can explain the difference between the `DataTable` in memory and the database on disk.

---

## Solution — compare after you finish

### Database setup (run once)

In **View → SQL Server Object Explorer** → `(localdb)\MSSQLLocalDB` → **Databases** → right-click → **Add New Database** → name `Store`. Then open a query window on `Store` and run:

```sql
CREATE TABLE Products
(
    Id    INT IDENTITY(1,1) PRIMARY KEY,
    Name  NVARCHAR(50)  NOT NULL,
    Price DECIMAL(18,2) NOT NULL,
    Stock INT           NOT NULL
);

INSERT INTO Products (Name, Price, Stock) VALUES
('Kaffe',   49.90, 20),
('Te',      39.90, 15),
('Kaka',    25.00, 30);
```

Install the NuGet package **`Microsoft.Data.SqlClient`** before compiling the form.

### Designer setup

| Control | `(Name)` | `Text` / notes |
|---|---|---|
| DataGridView | `dgvProducts` | `AutoSizeColumnsMode = Fill` |
| Button | `btnSave` | `Text = "Spara"` |
| TextBox | `txtSearch` | search text |
| Button | `btnSearch` | `Text = "Sök"` |
| Button | `btnRaise` | `Text = "Höj priser 10 %"` |

### `Form1.cs`

```csharp
using System;
using System.Data;
using System.Windows.Forms;
using Microsoft.Data.SqlClient;

namespace Store
{
    public partial class Form1 : Form
    {
        // LocalDB is a per-user SQL Server instance. TrustServerCertificate
        // avoids a certificate error on a local development machine.
        private readonly string _connectionString =
            "Data Source=(LocalDB)\\MSSQLLocalDB;" +
            "Initial Catalog=Store;" +
            "Integrated Security=True;" +
            "TrustServerCertificate=True";

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            ShowProducts("");
        }

        private DataTable LoadProducts(string search)
        {
            DataTable table = new DataTable();

            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                connection.Open();

                using (SqlCommand command = new SqlCommand())
                {
                    command.Connection = connection;

                    if (search == "")
                    {
                        command.CommandText =
                            "SELECT Id, Name, Price, Stock FROM Products ORDER BY Id";
                    }
                    else
                    {
                        // Always use a parameter for user input. Never build SQL
                        // by concatenating a TextBox into the command text.
                        command.CommandText =
                            "SELECT Id, Name, Price, Stock FROM Products " +
                            "WHERE Name LIKE @name ORDER BY Name";
                        command.Parameters.AddWithValue("@name", "%" + search + "%");
                    }

                    // ExecuteReader returns rows; DataTable.Load copies them
                    // into an in-memory table that the grid can display.
                    using (SqlDataReader reader = command.ExecuteReader())
                    {
                        table.Load(reader);
                    }
                }
            }

            return table;
        }

        private void ShowProducts(string search)
        {
            dgvProducts.DataSource = LoadProducts(search);

            // These columns exist because the SELECT lists them explicitly.
            dgvProducts.Columns["Id"].ReadOnly = true;
            dgvProducts.Columns["Price"].DefaultCellStyle.Format = "C2";
        }

        private void btnSearch_Click(object sender, EventArgs e)
        {
            ShowProducts(txtSearch.Text.Trim());
        }

        private void btnSave_Click(object sender, EventArgs e)
        {
            // The grid edits the DataTable in memory. Without this method the
            // changes disappear when the form closes.
            DataTable table = dgvProducts.DataSource as DataTable;

            if (table == null)
            {
                MessageBox.Show("Det finns inga rader att spara.");
                return;
            }

            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                using (SqlDataAdapter adapter = new SqlDataAdapter(
                    "SELECT Id, Name, Price, Stock FROM Products", connection))
                using (SqlCommandBuilder builder = new SqlCommandBuilder(adapter))
                {
                    // Update compares the DataTable's rows with the database
                    // and runs INSERT/UPDATE/DELETE for the changes.
                    adapter.Update(table);
                }
            }

            MessageBox.Show("Sparat.");
        }

        private void btnRaise_Click(object sender, EventArgs e)
        {
            using (SqlConnection connection = new SqlConnection(_connectionString))
            {
                connection.Open();

                using (SqlCommand command = new SqlCommand(
                    "UPDATE Products SET Price = Price * 1.10", connection))
                {
                    int rows = command.ExecuteNonQuery();
                    MessageBox.Show($"{rows} priser höjdes.");
                }
            }

            // Reload so the grid shows the database values, not stale rows.
            ShowProducts(txtSearch.Text.Trim());
        }
    }
}
```

### The SQL drill

```sql
-- All products under 50, cheapest first
SELECT * FROM Products
WHERE Price < 50
ORDER BY Price;

-- The two most expensive
SELECT TOP 2 * FROM Products
ORDER BY Price DESC;

-- Number of products and average price
SELECT COUNT(*) AS Antal, AVG(Price) AS Medelpris
FROM Products;

-- Names starting with K
SELECT * FROM Products
WHERE Name LIKE 'K%';
```

### Why it is written this way

- `LoadProducts` returns a **new** `DataTable` every call. Reusing one table and calling `Load` again would append or merge rows, which is not what a fresh search wants.
- `using` on `SqlConnection`, `SqlCommand`, `SqlDataReader`, `SqlDataAdapter`, and `SqlCommandBuilder` guarantees `Dispose` even if an exception is thrown. A leaked connection is a real bug, not just untidy code.
- `DataTable.Load(reader)` is the bridge from the database to the grid. The grid never talks to SQL Server directly.
- `adapter.Update(table)` is the only line that writes to the database. Comment it out and the edit survives only until the app closes — that is the exercise's “break it” step.
- `SqlCommandBuilder` generates the `INSERT`/`UPDATE`/`DELETE` commands by inspecting the `SELECT`. It needs a primary key; `Products.Id` is the key.
- `AddWithValue("@name", "%" + search + "%")` keeps the user's text out of the SQL string. If you concatenated it, a name containing `'` would break the query, and a malicious value could change its meaning.
- `ExecuteNonQuery` returns the number of affected rows. It is the right call for `UPDATE`/`INSERT`/`DELETE`; `ExecuteReader` is for `SELECT`.
- The search rebinds the grid to a filtered `DataTable`. Saving still uses a `SELECT` of the whole table, so edits to filtered rows are written correctly.

---

## Exam check

1. Vad är en primärnyckel?

2. Vilken SQL-sats hämtar `Name` och `Price` för alla produkter med `Price` över 100, sorterat dyrast först?

3. Vad är fel: `SELECT * FROM Products WHERE Name = "Kaffe";`

4. Vad gör `WHERE Name LIKE 'K%'`?

5. Varför kan en `DataGridView` visa ändringar som försvinner när programmet startas om?

6. Vad är ett ORM, och vilket ORM använder boken?

---

### Key

1. A column (or set of columns) whose value uniquely identifies each row; cannot be null or duplicated.
2. `SELECT Name, Price FROM Products WHERE Price > 100 ORDER BY Price DESC;`
3. Double quotes are identifiers in SQL Server; string literals need single quotes: `'Kaffe'`.
4. Rows whose `Name` starts with `K` (`%` = any sequence of characters).
5. The edits were only in the in-memory `DataTable`; `adapter.Update(table)` was never called, or the app re-loaded the old rows on startup.
6. Object-Relational Mapping: maps tables→classes and rows→objects, translating LINQ into SQL. The book uses **LINQ to SQL**; on .NET 8+ the modern equivalent is **Entity Framework Core** (not required in this course).

---

## Optional book reference (not required)

| Section | Pages | Do |
|---|---|---|
| 13.1 Introduction to DBMS | 809–810 | **Read.** Why not files; the layered picture. |
| 13.2 Tables, rows, columns | 811–813 | **Read.** Keys, data types, relationships. |
| 13.3 Creating a database in VS | 814–823 | **Skim.** The book uses the .NET Framework designer; you create the same tables in SQL Server Object Explorer. |
| 13.4 The `DataGridView` | 824–831 | **Do.** Bind a `DataTable` in code, format columns. |
| 13.5 Existing database + details view | 832–840 | **Skim.** Know what a details view and a binding navigator are. |
| 13.6 More data-bound controls | 841–852 | **Skim.** ComboBox bound to a table. |
| 13.7 SQL `SELECT` | 853–884 | **Read carefully.** Hand-write the queries. |

> **The one big difference from the book:** the book's Ch 13 drag-and-drop path (DataSet designer, TableAdapter, `UpdateAll`) only works on **.NET Framework**. Your course is **.NET 8+**, so you write the same job in code with **ADO.NET** (`Microsoft.Data.SqlClient`) and a **`DataTable`**. The SQL and the database concepts are identical; only the plumbing changes. This is the one chapter where following the book click-for-click will not work.

---

## Lab link

**Lab 5 stretch (optional):** persist the warehouse to SQL Server LocalDB instead of CSV. Minimum: Lab 5's `Items(Id, Type, Name, Price, Quantity, BestBefore, WarrantyMonths)` table (nullable type-specific columns), a `DataGridView` bound to a `DataTable`, and a Save button calling `adapter.Update(table)` as above. If the database setup fights you, keep CSV — the exam does not test the designer, and the lab's core is inheritance.

**Optional book practice:** Personnel Database (p. 882), Multiform Personnel DB, Hourly Pay Sorter, Employee Search, Highest/Lowest Pay Rate, Population Database.

Next: `docs/15` — delegates, lambdas, and LINQ: the last new syntax before exam drilling.
