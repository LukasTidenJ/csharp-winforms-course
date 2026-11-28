# Lab 5 — Store (graded, with report)

> **Do after:** lessons `22` and `26`–`30` (files, classes, properties, constructors, forms). **No deadline.** Graded + report. This is the main lab of the course.
> **Optional book practice:** Ch 10 *RetailItem Class* (p. 683), *Employee Class* (p. 682), *Area Class* (p. 684); Ch 11 *Playlist Application* (p. 743). If you want a warm-up, build *RetailItem*; otherwise start from the spec below.
> **Docs:** lessons 22 and 26–30. You need classes, properties, `List<T>`, `ToString`, files, and a second form. Inheritance and LINQ are not required.

---

## What you build

A small store back office: a product catalogue, a shopping cart, a checkout with VAT, and persistence to disk. One main form, one secondary form, one model layer.

```
┌─ Butiken ──────────────────────────────────────────────┐
│ Kategori: [Alla        ▼]   Sök: [ kaffe        ]       │
│ ┌───────────────────────────┐  ┌─────────────────────┐ │
│ │ Kaffe        49,90  10 st │  │ Kundvagn            │ │
│ │ Te           39,90   5 st │  │ Kaffe x2    99,80   │ │
│ │ Juice        25,00   0 st │  │ Te    x1    39,90   │ │
│ └───────────────────────────┘  │ ─────────────────── │ │
│ [Lägg i vagn]  [Redigera]      │ Summa:     139,70   │ │
│ [Ta bort]      [Ny produkt]    │ Moms 25%:   27,94   │ │
│                                │ Totalt:    139,70   │ │
│                                │ [Till kassan]       │ │
│                                └─────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

## Requirements

### Model (assessed — this is the OOP part)

1. `Product` class in its own file:
   - private fields `_id`, `_name`, `_category`, `_price`, `_stock`;
   - public properties with validation: `Name` non-empty, `Price >= 0`, `Stock >= 0`, `Category` non-empty;
   - `int Id { get; private set; }` or `{ get; }` assigned in the constructor;
   - a parameterless constructor **and** a parameterized one (the parameterless is needed for object initializers and loading);
   - `public override string ToString()` → `"Kaffe (49,90 kr, 10 st)"`;
   - `public Product Clone()` or a copy constructor (used by the edit dialog so Cancel really cancels).
2. `OrderLine` class: `Product Product`, `int Quantity`, `decimal LineTotal => Product.Price * Quantity`.
3. `Order` class: `List<OrderLine>` (private), `Add(Product, int)`, `RemoveAt(int)`, `decimal Subtotal`, `decimal Vat => Subtotal * 0.25m`, `decimal Total => Subtotal + Vat`, `Clear()`.
4. **No public fields** anywhere. The form never touches `_price`; it uses properties.
5. A `StoreRepository` (or static `StoreData`) that owns `List<Product>` and `List<Order>` and does load/save. Optional but recommended; it keeps the form thin.

### Catalogue

6. `ListBox` (or `DataGridView` — that is lesson 35, so treat it as optional here) showing products; a `ComboBox` filter by category ("Alla" first); a search TextBox filtering by name (case-insensitive, `Contains`).
7. **Ny produkt / Redigera** open a second form (`ProductForm`) with fields for name, category, price, stock:
   - Add mode: empty fields; Save validates and returns a new `Product`.
   - Edit mode: prefilled with a **clone**; Save returns the edited clone; Cancel returns `DialogResult.Cancel` and leaves the original untouched.
   - The second form never writes to the repository itself — it returns data; the main form applies it. (This is the design point of the lab.)
8. **Ta bort** asks for confirmation; refuses (message) if the product is in the cart.
9. **Stock is enforced:** cannot add more to the cart than `Stock`; message "Det finns bara 3 st i lager."

### Cart and checkout

10. **Lägg i vagn** takes the selected product and a quantity (a `NumericUpDown` 1–99, default 1); if the product is already in the cart, increase the quantity (but never above stock).
11. Cart list shows `Namn xAntal  LineTotal`; subtotal, VAT (25%), and total update on every change. Use `decimal`, format `"C"` or `"N2"`.
12. **Ta bort rad** removes the selected cart line.
13. **Till kassan**:
    - refuses an empty cart with a message;
    - decrements each product's `Stock` by the sold quantity;
    - clears the cart;
    - shows a receipt (`MessageBox` or a third small form) with date/time, lines, subtotal, VAT, total, and a receipt number;
    - saves products (and optionally the order) to disk.
14. **Persistence:** CSV `produkter.csv` next to the `.exe` (`Application.StartupPath`), UTF-8, one line per product: `Id;Name;Category;Price;Stock`. Load on `Form_Load`; save after every mutation and on `FormClosing`. Separator `;` (commas appear in Swedish decimals). Prices written with `InvariantCulture` and parsed with `InvariantCulture` — or always `sv-SE`; pick one and be consistent (document it).
15. If the CSV is missing → start with 5 sample products and say so in the status bar. If it is corrupt → message, keep the in-memory data, do not crash.

### Quality

16. All user input validated with `TryParse` and range checks; Swedish, specific messages.
17. All file operations in `try/catch` with a message that names the file.
18. `AcceptButton`/`CancelButton` on both forms; sensible Tab order; `MaxLength`; `Minimum`/`Maximum` on the `NumericUpDown`.
19. Title shows product count and cart count; a status strip is enough.
20. No `MessageBox.Show(ex.ToString())` anywhere. No empty `catch { }`.

---

## Build plan (two evenings, ~8 h)

**Evening 1 — model + catalogue**

1. `Product`, `OrderLine`, `Order` classes; compile with a tiny console-ish test button that adds three products and prints `ToString()` into a ListBox (30 min).
2. Main form layout: filter ComboBox, search box, product ListBox, buttons, cart ListBox, totals labels (45 min).
3. `RefreshProducts()` applying category + search, `RefreshCart()` recomputing totals (45 min).
4. `ProductForm` add/edit with validation and clone-on-edit (60 min).

**Evening 2 — cart, checkout, files, report**

5. Add-to-cart with stock checks; remove line; quantity merge (45 min).
6. Checkout: stock decrement, receipt, clear (45 min).
7. CSV load/save + sample data + error handling (60 min).
8. Monkey test, Tab order, messages, title/status (45 min).
9. Report (60–90 min, see template).

If you are behind at the end of evening 1, cut the category filter and the receipt form — not the model, not the CSV, not validation. Those three carry the grade.

---

## Report (required, 2–3 pages, Markdown or PDF)

Write it as a developer explaining decisions, not as a diary. Include:

1. **Overview** (½ page): what the program does, how to run it, file locations.
2. **Class diagram** (½ page): `Product`, `OrderLine`, `Order`, `ProductForm`, `MainForm`; arrows for "has-a" and "uses". Hand-drawn photo is fine.
3. **Design decisions** (1 page), answer all five:
   - Why are the fields private and the properties public? Give a concrete bug your validation prevents.
   - Why does the edit dialog work on a **clone** instead of the object in the list?
   - Why is the cart an `Order` with `OrderLine`s instead of two parallel `List<string>`/`List<decimal>`?
   - Where does the 25% VAT live, and why not in the form's button handler?
   - Why CSV with `;` and which culture did you use for decimals — and what would break on a machine with the other culture?
4. **Test log** (½ page): a table of 10 tests — input, expected, actual, pass/fail. Include at least: empty name, negative price, stock 0, add 6 of 5 in stock, remove product in cart, corrupt CSV, checkout empty cart, cancel edit, Swedish å/ä/ö round trip, restart persistence.
5. **Known limitations** (¼ page): what is missing or fragile, honestly.
6. **What I would do next** (¼ page): one or two concrete improvements with a reason.

Marking rewards: correct encapsulation, validation in the model, a clean form/model split, persistence that survives restart, a report that matches the code. It penalises: public fields, logic in button handlers that belongs in `Order`, silent `catch`, and a report that describes a program you did not write.

---

## Acceptance checklist

- [ ] Add product → appears in the list, survives restart
- [ ] Edit product → Cancel changes nothing; Save changes all fields, survives restart
- [ ] Delete product → confirmation; refused if in cart
- [ ] Filter by category + search by name work together; "Alla" resets
- [ ] Add to cart respects stock; adding again merges quantities; removing a line updates totals
- [ ] Subtotal, VAT, total correct to the öre for 0, 1, and 10 lines (check with a calculator)
- [ ] Checkout decrements stock, clears cart, shows a correct receipt, saves
- [ ] Checkout with empty cart → message, nothing changes
- [ ] Missing CSV → sample data; corrupt CSV → message, no crash
- [ ] å/ä/ö in names survive save/load
- [ ] Every `Parse` replaced by `TryParse`; every file op in `try/catch`
- [ ] Second form returns data, never mutates the repository
- [ ] Report present, class diagram matches the code, test log filled

## Common failures

| Failure | Cause | Fix |
|---|---|---|
| `NullReferenceException` on startup | `_products` used before `Load` filled it | initialise the list at declaration; load in `Form_Load` with `try/catch` |
| Totals off by öre | `double` for money | `decimal` everywhere; `0.25m` not `0.25` |
| Cart shows `Lab4.Product` | missing `ToString` override | `public override string ToString()` |
| Cancel in edit still changes the product | edited the object in the list directly | edit a `Clone()`, apply only on OK |
| Stock goes negative | no check at add/checkout | check in `Order.Add` or the form before adding; re-check at checkout |
| CSV shifts columns | product name contains `;` | forbid `;` in names or quote fields; validate |
| `49,90` becomes `4990` after reload | parse with wrong culture | one culture both ways, documented |
| Delete while in cart → crash at checkout | cart holds a removed product | refuse delete if referenced |
| Second form closes but data vanishes | form reused after `Close()` (disposed) | `new ProductForm()` each time, or `Hide()` and reset |
| `InvalidOperationException` on remove | removing from `List` inside `foreach` | iterate backwards or collect indices first |

## Stretch (not required for the grade)

- **Receipt as a third form** with `PrintDialog`/`PrintDocument` — only if printing already works on your machine.
- **Undo delete** with a one-item stack (`Product _lastDeleted`).
- **Low-stock warning** in the status bar (`products.Exists(p => p.Stock <= 2)` — a predicate; LINQ in lesson 34).
- **LINQ** for the filter and totals — allowed after lesson 34, not required; the exam will not ask for LINQ on the lab.

## Hand-in

`Lab4Store/` (no `bin/`, `obj/`), `README.txt`, `report.md` or `report.pdf`. Include the CSV only if you ship sample data you want the grader to see — the program must create it if missing.

Next: `labs/lab6-warehouse.md` (optional, after lessons 31–35).
