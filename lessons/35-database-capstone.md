# 35 — A database, SELECT and DataGridView

**Goal:** Create a LocalDB database, read it with SQL `SELECT` through ADO.NET into a `DataTable`, bind that table to a `DataGridView`, and write one change back with `UPDATE`.

**Before this:** `lessons/34-delegates-linq.md`

**Time:** 35–40 min

---

## The idea

A **DBMS** (database management system) stores data outside your program: tables of rows and columns, with types and rules, on disk, shared by many programs. SQL Server running as **LocalDB** is a private server for one developer — nothing to configure as a service — and the database file lives in your user profile. A table `Products` has a fixed set of columns (`Id`, `Name`, `Price`, `Stock`); a row is one product.

**SQL** is the language you send to the DBMS. `SELECT Name, Price FROM Products WHERE Price < 50` reads rows; `WHERE` filters and `ORDER BY` sorts, while `INSERT`, `UPDATE` and `DELETE` change data. SQL is not C#: strings use single quotes (`'Kaffe'`), comparison is `=` not `==`, and conditions join with `AND`/`OR`. `SELECT *` returns every column; naming the columns keeps the program stable when the table grows.

**ADO.NET** is the built-in bridge. `SqlConnection` opens a connection using a connection string (server, database, security), `SqlCommand` carries one SQL statement plus its parameters, and `SqlDataAdapter.Fill` copies the result into a `DataTable` — an in-memory table of rows and columns. Assign that table to `dgvProducts.DataSource` and the grid shows it; edits in the grid change the table's rows, not the database. Parameters (`@name`) keep values out of the SQL text, so typed text cannot inject SQL.

## Type it

1. View → SQL Server Object Explorer → `(localdb)\MSSQLLocalDB` → Databases → right-click → Add New Database → name `Store`. Right-click `Store` → New Query, paste this, and press Execute:

```sql
CREATE TABLE Products (
    Id    INT IDENTITY(1,1) PRIMARY KEY,
    Name  NVARCHAR(50)   NOT NULL,
    Price DECIMAL(18,2)  NOT NULL,
    Stock INT            NOT NULL
);
INSERT INTO Products (Name, Price, Stock) VALUES ('Kaffe', 49.90, 10);
INSERT INTO Products (Name, Price, Stock) VALUES ('Te', 39.90, 25);
INSERT INTO Products (Name, Price, Stock) VALUES ('Kaka', 19.90, 40);
```

2. Add the NuGet package `Microsoft.Data.SqlClient` to the project.
3. Form: `dgvProducts` (DataGridView) and `btnLoad` (Button, `Text = "Ladda"`). Add the two `using` lines at the top of `Form1.cs`; the field and handler go inside `Form1`:

```csharp
using Microsoft.Data.SqlClient;
using System.Data;

private string cs = "Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=Store;" +
                    "Integrated Security=True;TrustServerCertificate=True";  // field in Form1
private void btnLoad_Click(object sender, EventArgs e)
{
    string sql = "SELECT Id, Name, Price, Stock FROM Products";

    // using closes the connection even if Fill throws.
    using (SqlConnection conn = new SqlConnection(cs))
    {
        conn.Open();
        SqlCommand cmd = new SqlCommand(sql, conn);

        SqlDataAdapter adapter = new SqlDataAdapter(cmd);
        DataTable table = new DataTable();   // empty, no rows yet
        adapter.Fill(table);                 // rows arrive here
        dgvProducts.DataSource = table;      // the grid shows the table
        dgvProducts.Columns["Id"].ReadOnly = true;
    }
}
```

Run it: three rows appear. The `DataTable` is a snapshot — editing a cell changes only the table until you send an `UPDATE`.

**Why**

- A connection string names the server and database; `Integrated Security=True` means your Windows login, so no password sits in code.
- `SqlCommand` keeps the SQL text and its parameters together, separate from the values.
- `Fill` reads the result set and builds columns and rows; `DataSource` then binds the grid to that table.
- `using` guarantees the connection is closed, because an open connection is a limited resource.

## Exercise — build it yourself

1. Add `txtSearch` (TextBox), `btnSearch` (Button, `Text = "Sök"`) and `lblCount` (Label).
2. In `btnSearch_Click`, select all four columns where `Name LIKE @name`, with `@name` set to `"%" + txtSearch.Text + "%"`; fill a `DataTable` and bind it as in `btnLoad`.
3. Show the row count in `lblCount`, for example `"1 rad"`.
4. Add `btnSave` (`Text = "Spara"`) that sends `UPDATE Products SET Stock = @stock WHERE Id = @id` using `dgvProducts.CurrentRow`.
5. Run `btnLoad`, change a Stock cell, click Spara, then Ladda again and confirm the value stayed.

## Solution — compare after you finish

| Control | Name | Property |
|---|---|---|
| TextBox | `txtSearch` | `Text` = `""` |
| Button | `btnSearch` | `Text` = `Sök` |
| Button | `btnSave` | `Text` = `Spara` |
| Label | `lblCount` | `Text` = `""` |

```csharp
private void btnSearch_Click(object sender, EventArgs e)
{
    string sql = "SELECT Id, Name, Price, Stock FROM Products WHERE Name LIKE @name";
    using (SqlConnection conn = new SqlConnection(cs))
    {
        conn.Open();
        SqlCommand cmd = new SqlCommand(sql, conn);
        cmd.Parameters.AddWithValue("@name", "%" + txtSearch.Text + "%");
        SqlDataAdapter adapter = new SqlDataAdapter(cmd);
        DataTable table = new DataTable();
        adapter.Fill(table);
        dgvProducts.DataSource = table;
        dgvProducts.Columns["Id"].ReadOnly = true;
        lblCount.Text = table.Rows.Count + " rader";
    }
}

private void btnSave_Click(object sender, EventArgs e)
{
    if (dgvProducts.CurrentRow == null) { lblCount.Text = "Ingen rad"; return; }

    DataGridViewRow row = dgvProducts.CurrentRow;
    string sql = "UPDATE Products SET Stock = @stock WHERE Id = @id";
    using (SqlConnection conn = new SqlConnection(cs))
    {
        conn.Open();
        SqlCommand cmd = new SqlCommand(sql, conn);
        cmd.Parameters.AddWithValue("@stock", row.Cells["Stock"].Value);
        cmd.Parameters.AddWithValue("@id", row.Cells["Id"].Value);
        cmd.ExecuteNonQuery();               // rows changed; no result set
        lblCount.Text = "Sparat";
    }
}
```

**Why**

- `%` is the LIKE wildcard, so an empty box matches every name and `"ka"` matches `Kaka` and `Kaffe`.
- Parameters are sent separately from the SQL text, so a name containing `'` cannot break the statement.
- `CurrentRow` is the row the user last selected; `Cells["Stock"].Value` reads the edited cell by column name.
- `WHERE Id = @id` limits the update to one row, because `Id` is the primary key.
- `ExecuteNonQuery` returns the number of affected rows; `Fill` is for reading, `ExecuteNonQuery` for changing.

## Check yourself

1. Why write `SELECT Name, Price FROM Products` instead of `SELECT *`?
2. What does `Fill` put in the `DataTable`, and does it change the database?

**Key:** 1. It lists exactly the columns the code uses; new columns cannot break the grid, and the intent is explicit. 2. One table row per result row with the selected columns; reading copies data only — `INSERT`, `UPDATE` and `DELETE` change the database.

**Next:** `labs/lab6-warehouse.md` combines the last five lessons — abstract `Item`, `Perishable`/`Durable`, `IStorable`, `IDiscountable`, a `List<Item>` and a database-backed grid. Then test yourself with `exam/mock-1.md`, `exam/mock-2.md` and `exam/mock-3.md`.
