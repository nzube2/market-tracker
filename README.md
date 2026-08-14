# MarketTrack - Electrical Inventory Management System

A complete inventory management system for electrical/lighting retail businesses built with Node.js, Express, and SQLite.

## Features

✅ **Product Management**
  - SKU tracking for each product
  - Supplier information stored with products
  - Restock history with date tracking
  - Low stock alerts
  - More Info modal for detailed product information

✅ **Sales Tracking**
  - Record sales with automatic stock deduction
  - Real-time profit calculation (Revenue - COGS - Expenses)
  - Filter sales by period, date, or product name
  - Export sales reports as CSV
  - Revenue charts by period

✅ **Expense Management**
  - Log expenses with categories and types
  - Breakdown by category with progress bars
  - Monthly profit summary
  - Export expense reports as CSV

✅ **Categories**
  - Chandelier
  - Bulbs
  - Pop Lights
  - Wall Brackets
  - Switches
  - Sockets
  - Cables & Wires
  - Fittings
  - Circuit Breakers
  - Tools
  - Others

✅ **Dashboard**
  - Real-time KPI cards (Revenue, COGS, Expenses, Net Profit)
  - Interactive charts (hourly, daily, monthly, yearly)
  - Top selling products list
  - Low stock alerts
  - Recent sales activity

## System Requirements

- **Node.js** 22.5.0 or higher (required — the database uses Node's built-in `node:sqlite` module, not a separate package)
- **npm** (comes with Node.js)
- Any modern web browser

## Installation & Setup

### Step 1: Install Node.js
Download and install from: https://nodejs.org/

### Step 2: Extract or Navigate to the Project
```bash
cd /path/to/markettrack
```

### Step 3: Install Dependencies
```bash
npm install
```

This installs:
- Express (web server)
- cors (cross-origin support)

The database itself doesn't need a separate package — it runs on Node's built-in `node:sqlite` module, which is why Node 22.5+ is required (see System Requirements above).

### Step 4: Start the Server
```bash
npm start
```

You should see:
```
╔══════════════════════════════════════╗
║     MarketTrack Inventory System     ║
╠══════════════════════════════════════╣
║  Running at: http://localhost:3000   ║
║  Database:   db/inventory.db         ║
║                                      ║
║  Press Ctrl+C to stop                ║
╚══════════════════════════════════════╝
```

### Step 5: Open the Application
Open your browser and go to:
```
http://localhost:3000
```

## Project Structure

```
markettrack/
├── server.js                 # Main Node.js server
├── package.json             # Dependencies configuration
├── db/
│   └── database.js          # SQLite database setup
├── routes/
│   ├── products.js          # Product API endpoints
│   ├── sales.js             # Sales API endpoints
│   └── expenses.js          # Expenses API endpoints
└── public/
    └── index.html           # Frontend application

```

## Database

The system uses SQLite, which stores data locally in:
```
markettrack/db/inventory.db
```

**No server needed** - SQLite is embedded and creates a single database file on your computer.

### Tables
- **products** - Product inventory with SKU, supplier, prices, stock
- **restock_history** - Track all stock additions with dates and prices
- **sales** - All sales transactions with profit calculations
- **expenses** - All expense entries with categories

## How to Use

### 1. Adding Products
1. Go to **Products** page
2. Click **"+ Add product"**
3. Fill in:
   - Product name (e.g., "LED BULB 9W E27")
   - SKU (e.g., "LED-9W-E27")
   - Category
   - Supplier name
   - Buy price (what you paid)
   - Sell price (retail price)
   - Quantity in stock
   - Low stock threshold (alert when below this)

### 2. Recording Sales
1. Go to **Sales** page
2. Click **"+ Record sale"**
3. Select product, quantity, and selling price
4. System automatically:
   - Deducts from stock
   - Calculates profit
   - Tracks COGS

### 3. Logging Expenses
1. Go to **Expenses** page
2. Click **"+ Log expense"**
3. Enter description, category, amount, type
4. System automatically updates net profit calculation

### 4. Viewing Reports
1. **Dashboard** - Overview of all metrics
2. **Sales** - View all sales, filter by period, export as CSV
3. **Expenses** - View all expenses, export as CSV

## Export Reports

Both Sales and Expenses pages have an **"📥 Export"** button that downloads a CSV file you can open in Excel.

### Sales Report includes:
- Date, Time, Product, Qty, Sell Price, Buy Price, Revenue, COGS, Gross Profit

### Expenses Report includes:
- Date, Description, Category, Type, Amount

## Profit Formula

```
Net Profit = Total Sales Revenue - Cost of Goods Sold - Total Expenses

Where:
- Revenue = Sum of (Qty Sold × Selling Price)
- COGS = Sum of (Qty Sold × Buy Price)
- Expenses = Sum of all logged expenses
```

## Troubleshooting

### Port 3000 already in use
The app runs on port 3000 by default. If it's in use, modify in `server.js`:
```javascript
const PORT = process.env.PORT || 3001;  // Change 3001 to any free port
```

### Database errors
Delete `db/inventory.db` and restart. A fresh database will be created automatically.

### Cannot install dependencies
```bash
rm -rf node_modules package-lock.json
npm install
```

## Backing Up Your Data

Your data is stored in:
```
markettrack/db/inventory.db
```

**To backup:** Simply copy this file to a safe location.

## Moving to a New Device

The app itself is just code — your records only live in `db/inventory.db`. Installing MarketTrack fresh on another computer (via `npm install`) will **not** bring your data with it; you'll start with an empty database unless you carry the file over yourself.

To preserve your records when moving to another device:

1. On the old device, locate `markettrack/db/inventory.db`. If the app was running recently, you may also see `inventory.db-wal` and `inventory.db-shm` sidecar files next to it (used for write-ahead logging) — copy those too if present, or fully stop the server first so SQLite checkpoints everything into the main `.db` file.
2. Copy `inventory.db` (and any `-wal`/`-shm` files) to the new device.
3. On the new device, install the app normally (`npm install`), but **before running `npm start` for the first time**, place the copied `inventory.db` into that installation's `db/` folder (create the folder if it doesn't exist yet).
4. Start the server as usual — it will detect the existing database and use it instead of creating a new empty one.

If you skip this and start the new install first, it'll generate its own empty `db/inventory.db`. You can still swap in your backed-up file afterward — just stop the server first, replace the file, and restart.

## Performance

- **SQLite** is perfect for single-user systems
- Data persists even after closing the browser
- No internet connection needed
- Database file is typically < 1MB until you have thousands of records

## Support

For issues:
1. Check that Node.js is installed: `node --version`
2. Check port 3000 is available
3. Check `db/inventory.db` exists and is readable
4. Restart the application: `npm start`

---

**MarketTrack v1.0** - Built for Nigerian electrical/lighting retailers
