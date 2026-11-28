# Lab 6 — Warehouse (optional, grade lift)

> **Do after:** lessons `31`–`35` (inheritance, polymorphism, interfaces, LINQ, database). **No deadline. Optional.** A clean Lab 5 beats a broken Lab 6; do this only if Lab 5 is finished and you can still answer the exam questions from lessons 11–30.
> **Optional book practice:** Ch 12 *Ship, CruiseShip, CargoShip* (p. 805), *String Extension Methods* (p. 806), *Crypto Interface* (p. 806); Ch 15 for the summary queries. Extra reps only; the lab below is self-contained.
> **Docs:** lessons 31–35. Reuses Lab 5's repository/CSV habits. Read the five lessons **before** starting; the LINQ summary needs lesson 34. If you have not read them, skip Lab 6; Lab 5 and the mocks are worth more.

---

## What you build

A warehouse inventory where **one list holds different kinds of items**, each behaving differently. This is the lab that proves you understand inheritance and polymorphism rather than just naming them.

```
┌─ Lager ───────────────────────────────────────────────┐
│ [Alla ▼]  Sök: [            ]     [Lägg till]         │
│ ┌───────────────────────────────────────────────────┐ │
│ │ Mjölk (färskvara, bäst före 2026-12-01) 12,50     │ │
│ │ Borrmaskin (hållbar, garanti 24 mån)   899,00     │ │
│ │ Filmjölk (färskvara, bäst före 2026-11-28) 18,90  │ │
│ └───────────────────────────────────────────────────┘ │
│ Totalt lagervärde: 4 512,40 kr                        │
│ Utgående inom 3 dagar: 2 st  |  Garanti > 12 mån: 1   │
└───────────────────────────────────────────────────────┘
```

## Requirements

1. **`abstract class Item`** in its own file:
   - `int Id`, `string Name`, `decimal Price`, `int Quantity` with validation (properties, not fields);
   - `public abstract string Describe();`
   - `public virtual decimal InventoryValue => Price * Quantity;`
   - `public override string ToString() => Describe();`
2. **`class Perishable : Item`**: `DateTime BestBefore`; `Describe()` includes the date and "färskvara"; override `InventoryValue` to apply a 50% discount when `BestBefore` is within 3 days (and 0 when expired — decide and document).
3. **`class Durable : Item`**: `int WarrantyMonths`; `Describe()` includes "hållbar" and the warranty; a `bool HasLongWarranty => WarrantyMonths >= 12`.
4. **`interface IStorable`**: `string ToCsv();` — implemented by both derived classes, each writing its own fields (type tag first: `F;...` / `D;...`).
5. **`interface IDiscountable`**: `decimal DiscountRate { get; }` — implemented by `Perishable` only; the form checks `item is IDiscountable` and shows the discount.
6. **One list:** `List<Item> _items`. The `ListBox` is filled by a single loop calling `Describe()`; no `if (item is Perishable)` in the display loop.
7. **Add dialog** (second form or inline panel): choose type with radio buttons, common fields + type-specific field(s); returns an `Item` (the factory). Keep `private int _nextId = 1;` in the form and make `Id` settable (`public int Id { get; set; }`), so the object initializer below compiles:
   ```csharp
   private Item CreateItem()
   {
       // after normal validation
       decimal price = decimal.Parse(txtPrice.Text);
       int qty = int.Parse(txtQuantity.Text);
       int id = _nextId++;                   // one field for the whole app

       if (radPerishable.Checked)
           return new Perishable { Id = id, Name = txtName.Text, Price = price, Quantity = qty,
                                   BestBefore = dtpBestBefore.Value.Date };
       return new Durable { Id = id, Name = txtName.Text, Price = price, Quantity = qty,
                            WarrantyMonths = (int)numWarranty.Value };
   }
   ```
8. **Summary panel** (LINQ, lesson 34): total inventory value (`Sum`), count expiring within 3 days (`Count` + `Where`), count with warranty ≥ 12 months (`OfType<Durable>().Count(...)` or `is`), grouped count/value per kind (`GroupBy`).
9. **Sort/Filter:** a ComboBox "Alla / Färskvaror / Hållbara" filtering with `OfType<Perishable>()` / `OfType<Durable>()`; a search box on name.
10. **Persistence:** `lager.csv`, UTF-8, one line per item with a type tag; load uses a `switch` on the tag to construct the right subclass (the factory again). Missing file → samples; corrupt line → skip with a status message, do not crash.
11. **Extension method** (book §12.4): `static class ItemExtensions { public static string ShortLabel(this Item item) => ...; }` used somewhere real (e.g. the ListBox or a tooltip).
12. Validation, Swedish messages, `try/catch` on file I/O, `AcceptButton`/`CancelButton` — same standard as Lab 5.

## Report (1–2 pages)

1. Class diagram with `Item`, `Perishable`, `Durable`, both interfaces, the form(s).
2. **Answer precisely:**
   - Which method call in your display loop is polymorphic, and what decides which `Describe()` runs?
   - Why can `Item` be abstract but `Perishable` not?
   - Why does `Perishable` implement `IDiscountable` and `Durable` not — and how does the form check without knowing the concrete type?
   - What would break if `Describe()` were not `virtual`/`override`?
   - How does the CSV loader know which subclass to create, and why is that a factory?
3. Test log: 8 cases including expired item, warranty boundary (11/12 months), filter + search together, corrupt CSV line, restart persistence.
4. Known limitations.

## Acceptance checklist

- [ ] `new Item(...)` does not compile (abstract) — verify and mention in the report
- [ ] One `List<Item>` shows both kinds with different text
- [ ] Perishable within 3 days shows the discount; expired behaves as documented
- [ ] `OfType`/`is` used only where the type matters (summary, filter), never in the display loop
- [ ] CSV round-trips both types; corrupt line skipped with a message
- [ ] Totals correct (check by hand for 3 items)
- [ ] Extension method used and in scope
- [ ] Report answers the five questions with references to your own code

## Stretch

- **Database:** replace CSV with LocalDB + ADO.NET (lesson 35): table `Items(Id, Type, Name, Price, Quantity, BestBefore, WarrantyMonths)`, a `DataGridView` bound to a `DataTable`, and a Save button that calls `adapter.Update(table)`. Nullable columns for the type-specific fields. The book's `UpdateAll`/TableAdapter designer is .NET Framework-only; lesson 35 has the .NET 8+ version. Only if the database cooperates — CSV is fully acceptable.
- **Expiry report:** a second form listing items expiring within 7 days, sorted by date, with a "kassera" button that sets quantity to 0.
- **Generic repository:** `Repository<T> where T : Item` — beyond the book, only for fun.

Do not start a WPF rewrite, a login system, or a plugin architecture. The exam does not reward it.

## Hand-in

`Lab5Warehouse/` + `README.txt` + `report.md`. State clearly whether the database stretch is included.

Next: `labs/lab7-capstone.md` (optional) — combines classes, LINQ, CSV, and a second form. After it: mocks, weak spots, cheat sheet, sleep. No dates.
