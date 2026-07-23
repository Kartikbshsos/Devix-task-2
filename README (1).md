# DeviX Solutions — Bike Showroom & Service Management System

A console-based Python application for managing a bike showroom's inventory,
sales, and service/maintenance records. Every bike is assigned a unique,
auto-incremented **Bike ID** (format `DVX-XXX`) that acts as the primary
reference key across the Showroom module, the Sales log, and the Service
module.

> Built for **DeviX Solutions — Internship Program 2026**
> Founder: Ramgopal Prajapati (Ram Sir) · ramsirdevix@gmail.com

## Features

### Showroom Module
- **Auto-generated unique Bike ID** — every new bike gets the next
  sequential ID (`DVX-001`, `DVX-002`, `DVX-003`, ...), used everywhere.
- **Add new bike** — captures model, brand, color, price, year, fuel type,
  and engine capacity.
- **View all available bikes** — full details for every bike currently in
  stock, with an option to also list sold bikes.
- **Search bike** — by Bike ID, model name, or brand name (partial,
  case-insensitive matches for model/brand).
- **Mark bike as Sold** — records the sale (price, customer, date, time) in
  `sales.txt` and removes the bike from the *available* inventory view
  (its record and ID are preserved for history — see note below).

### Service Module
- **Log service entry** — by Bike ID: issue/description, service date,
  cost, and mechanic name.
- **View complete service history** — for a specific Bike ID, including
  total number of services and total amount spent.
- **Generate daily / monthly service reports** — filter by a specific date
  or year-month, see all matching entries and total revenue, with an option
  to save the report to its own `.txt` file.

### Security
- **Admin login** — simple username/password gate (stored in
  `admin_credentials.txt`) required before any management feature is
  accessible. 3 failed attempts and the program exits.

### Reliability
- All data is stored in plain, human-readable `.txt` files so records
  persist across runs.
- Invalid menu choices, empty fields, non-numeric prices/years, bad dates,
  and unknown Bike IDs are all caught with clear messages — no crashes.
- Malformed lines in any data file are skipped with a warning instead of
  breaking the whole program.

## Why Bike Records Aren't Deleted on Sale

Bike IDs must remain unique **forever** and must stay usable as a lookup key
in the Service module even after a bike is sold (a shop still needs to look
up service history for a bike it sold last year). So `mark_sold()` does not
delete the bike — it flips its `status` field from `Available` to `Sold` and
logs the transaction in `sales.txt`. The **"View Available Bikes"** screen
only shows `Available` bikes by default (matching the "remove from available
inventory" requirement), with an optional toggle to also display sold ones.

## Files

| File                     | Purpose                                                              |
|--------------------------|------------------------------------------------------------------------|
| `bike_showroom.py`       | Main program — run this to start the system.                        |
| `bikes.txt`              | Showroom inventory (all bikes, available + sold). Sample data included. |
| `sales.txt`              | Sales log, updated whenever a bike is marked Sold.                  |
| `service.txt`            | Service/maintenance log, updated on every service entry.            |
| `admin_credentials.txt`  | Admin login credentials (`username\|password`, one per line).       |
| `README.md`              | This file.                                                           |

## Requirements

- Python 3.6 or newer (standard library only — no external packages needed).

## How to Run

1. Unzip the project folder and open a terminal inside it.
2. Run:

   ```bash
   python bike_showroom.py
   ```

   or, on some systems:

   ```bash
   python3 bike_showroom.py
   ```

3. Log in with the admin credentials (default: `admin` / `devix123` — change
   these in `admin_credentials.txt` before real use).
4. Choose **Showroom Module** or **Service Module** from the main menu and
   follow the on-screen prompts.

## Default Admin Credentials

```
Username: admin
Password: devix123
```

Stored in `admin_credentials.txt` as `admin|devix123`. Edit that file (or
add more `username|password` lines) to change or add admin accounts.
**Note:** credentials are stored in plain text for simplicity — this is
adequate for an internship/learning project but not for production use.

## Data File Formats

**`bikes.txt`** (one bike per line):
```
BikeID|Model|Brand|Color|Price|Year|FuelType|EngineCapacity|Status
DVX-001|Pulsar NS200|Bajaj|Black|145000.00|2025|Petrol|200cc|Available
```

**`sales.txt`** (one sale per line, header row on top):
```
BikeID|Model|Brand|SoldPrice|CustomerName|SoldDate|SoldTime
DVX-002|Activa 6G|Honda|90000.00|Ramesh Kumar|2026-07-23|10:12:38
```

**`service.txt`** (one service entry per line, header row on top):
```
BikeID|Issue|ServiceDate|Cost|MechanicName|LoggedTimestamp
DVX-001|Engine noise|2026-07-20|1500.00|Suresh|2026-07-23 10:12:38
```

Three sample bikes (`DVX-001`–`DVX-003`) are pre-loaded in `bikes.txt` so
the system has data to browse right away. The Bike ID counter automatically
continues from the highest existing ID, so the next bike you add will be
`DVX-004`.

## Sample Walkthrough

1. Log in as `admin` / `devix123`.
2. **Showroom Module → Add New Bike** → fill in the details → note the
   assigned ID (e.g. `DVX-004`).
3. **Showroom Module → View Available Bikes** to confirm it's listed.
4. **Service Module → Log Service Entry** → enter `DVX-004` with an issue,
   date, cost, and mechanic.
5. **Service Module → View Service History by Bike ID** → enter `DVX-004`
   to see the logged entry.
6. **Showroom Module → Mark Bike as Sold** → enter the Bike ID, confirm,
   enter sold price and customer name — the bike disappears from the
   available list and appears in `sales.txt`.
7. **Service Module → Generate Daily / Monthly Service Report** to see a
   summary of all service activity for a chosen day or month.

## Error Handling Highlights

- Missing data files are auto-created on first run.
- Malformed lines in `bikes.txt` / `service.txt` are skipped with a warning
  instead of crashing the program.
- All numeric inputs (price, year, cost) are validated and re-prompted on
  invalid entries.
- Dates must be in `YYYY-MM-DD` format; invalid dates are rejected with a
  helpful message (blank input defaults to today's date where applicable).
- Searching/logging service for a non-existent Bike ID gives a clear
  "not found" message rather than failing silently.
- Admin login is limited to 3 attempts before the program exits.
- `Ctrl+C` at any point exits cleanly with a goodbye message.

## Customization Ideas

- Add bike image paths or additional spec fields.
- Support multiple admin roles (e.g. sales staff vs. service staff).
- Export sales/service reports to CSV for spreadsheet analysis.
- Add a "next service due" reminder based on the last service date.

---
DeviX Solutions — Internship Program 2026
