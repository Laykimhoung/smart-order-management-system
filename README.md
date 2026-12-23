<div align="center">

<img src="assets/logo.png" alt="Smart Order Management System Logo" width="130" />

# Smart Order Management System

**Desktop café ordering and management platform with role-based dashboards, QR tickets, PDF/Excel exports, and live sales analytics**  
*Angkor University · Window Application Development · C# · .NET Framework 4.8 WinForms · SQL Server*

<p>
  <img src="https://img.shields.io/badge/course-Window%20Application%20Development-512BD4?style=flat-square&labelColor=18191D" alt="Window Application Development" />
  <img src="https://img.shields.io/badge/framework-.NET%20Framework%204.8%20%7C%20WinForms-18191D?style=flat-square" alt=".NET Framework 4.8 WinForms" />
  <img src="https://img.shields.io/badge/language-C%23-9C27B0?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/database-SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="Microsoft SQL Server" />
</p>

<p>
  <a href="#about-the-project">About</a> •
  <a href="#features">Features</a> •
  <a href="#system-workflow">Workflow</a> •
  <a href="#core-modules">Core Modules</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#getting-started">Setup</a> •
  <a href="#database-setup">Database</a> •
  <a href="#contributors">Contributors</a>
</p>

</div>

> A desktop-based Smart Order Management System built with **C# WinForms
> (.NET Framework 4.8)** and **Microsoft SQL Server** for a **Year 2
> Semester 2** university project.

------------------------------------------------------------------------

## 📚 Table of Contents

-   [Project Overview](#-project-overview)
-   [Features](#-features)
-   [Technology Stack](#-technology-stack)
-   [System Workflow](#-system-workflow)
-   [Installation & Setup](#-installation--setup)
-   [Database Setup](#-database-setup)
-   [Product Images Setup](#-product-images-setup)
-   [Generate Demo Data](#-generate-demo-data)
-   [Database Connection](#-database-connection)
-   [UI Preview](#-ui-preview)
-   [Contributors](#-contributors)
-   [License](#-license)

------------------------------------------------------------------------

## About the Project

**Smart Order Management System** is a team C# desktop application built for our second-year **Window Application Development** course at **Angkor University** (Year 2, Semester 2). Designed for a local café workflow (*Jinghab Cafe*), it connects **Admin**, **Staff**, and **Customer** roles through a single **Windows Forms (.NET Framework 4.8)** application backed by **Microsoft SQL Server**.

- **End-to-end café workflow:** Handles walk-in customer ordering, daily waiting numbers, QR order tickets, invoice printing, live staff order tracking, and executive reporting.
- **Built to practice .NET desktop engineering:** Demonstrates multi-form navigation, embedded child dashboards, ADO.NET parameterized SQL transactions, `DataGridView` filtering, `Timer`-driven live refreshes, WinForms charting, QR generation, and PDF/Excel document export.
- **Cambodian café flavor:** Preloaded with **50 café items** across 5 categories featuring local favorites (e.g., *Coffee Tmorpel*, *Te Krouch Chhmar*, *Tuk Ampov*, *Sticky Rice with Mango*, and *Kampot Pepper Vanilla Ice Cream*).

---

## Key Highlights

- **Role-Based Entry & Authentication:** Launches from `LoginChoiceForm` into separate **Admin**, **Staff**, and **Customer** flows (`AdminLoginForm`, `LoginForm`, `CustomerLoginForm`) with SQL-backed role validation, password visibility toggle, and walk-in customer registration.
- **Customer Ordering, QR Tickets & Receipts:** Category-filtered visual product catalog rendered dynamically from SQL Server `VARBINARY(MAX)` images, interactive cart with quantity controls and notes, **transactional order placement**, daily auto-incrementing **waiting numbers (`0001`–`0999`)**, **QRCoder** ticket generation (`ECCLevel.Q`), and auto-saved PDF receipt printing via `Microsoft Print to PDF` (`C:\Invoice`).
- **Staff Operations & Live Activity Feed:** Embedded multi-view `StaffDashboard` with **5-second auto-refresh** on recent orders, customer records, and order lists—plus a **500 ms** live `OrderLogs` activity feed, date-range and keyword search filtering, `STRING_AGG` item summaries, and a read-only staff profile view (`SettingForm`).
- **Admin Management, Reports & Analytics:** Complete back-office suite (`AdminDashboard`) featuring KPI overview cards, **User CRUD** (`ManageUsersForm` / `AddEditUserForm`) with role filtering, **Order History** with drill-down `OrderDetailsForm` and **iTextSharp PDF invoice export**, customizable **Daily/Weekly/Monthly/Yearly Reports** exported to **Excel (`EPPlus`)** and **PDF (`iTextSharp`)**, and **DataVisualization charts** (Line revenue trend, Bar top products, Doughnut least-ordered products).
- **Rich Database Schema & Demo Seeder:** Includes 4 SQL scripts creating a normalized **10-table `SmartOrderDB` schema** (with persisted computed `Subtotal` column), **6 seeded user accounts**, **50 product records & `.jpg` images**, **359 sample customers**, and a **10,000-order historical data generator** (`4-Demo_1K_Data.sql`).

---

## Features

### 👨‍💼 Admin
- Secure administrator login
- Dashboard overview with KPI cards, recent orders, and today's summary
- Manage Admin & Staff accounts (Add, Edit, Delete, Search, and Role filter)
- View order history with staff/date filtering and detailed line-item modal
- Generate order reports (`Daily`, `Weekly`, `Monthly`, `Yearly`, or custom range)
- Export reports to **PDF** (`iTextSharp`) and **Excel** (`EPPlus`), and export individual order invoices as A4 PDFs
- Visual analytics charts for revenue trends, top-selling products, and least-selling products

### 👨‍🔧 Staff
- Secure staff login (with shift tracking per logged-in user)
- Real-time home dashboard (auto-refreshes every **5 seconds**)
- View and filter customer records and total spend
- View and search orders with date-range filters and combined item summaries (`STRING_AGG`)
- Monitor the live `OrderLogs` activity feed (auto-refreshes every **500 ms**)
- View logged-in staff profile (`SettingForm`) and launch **Customer Mode**

### 👤 Customer
- No account required — walk-in registration with name and optional phone number
- Browse 50 products across 5 categories (*Coffee*, *Tea*, *Drink*, *Dessert*, *Ice-Cream*)
- Interactive cart with add/remove quantity controls, clear cart, and order notes
- Automatic daily waiting number (`0001`–`0999`) generated on order confirmation
- Order details summary with scannable **QR code** (`QRCoder`)
- Invoice confirmation, payment logging, and auto-saved PDF receipt (`Microsoft Print to PDF`)

---

## System Workflow

```mermaid
flowchart TD
    Open["Open Café System"]
    Admin["Admin Login"]
    Staff["Staff Login"]
    Customer["Customer Enters Name & Optional Phone"]
    Menu["Browse Menu & Add Items to Cart"]
    Order["Place Order"]
    Ticket["Get Waiting Number & QR Ticket"]
    Pay["Confirm Payment & Print Receipt"]
    StaffView["Staff Tracks Live Orders & Activity"]
    AdminView["Admin Views History, Charts & Reports"]

    Open --> Admin --> AdminView
    Open --> Staff --> StaffView
    Staff -->|"Customer Mode"| Customer
    Customer --> Menu --> Order --> Ticket --> Pay
    Order --> StaffView
    Pay --> StaffView
    Pay --> AdminView
```

---

## Core Modules

| Module | Source | Key Features | Technical Details |
| :--- | :--- | :--- | :--- |
| **Login & Role Routing** | `Forms/Login/LoginChoiceForm.cs`, `AdminLoginForm.cs`, `LoginForm.cs`, `Customer Login Form.cs` | Entry hub for Admin/Staff/Customer, input validation, show-password toggle, customer registration | Parameterized `SqlCommand` role checks against `Users` & `Roles` tables |
| **Customer Portal** | `Forms/Customer/CustomerDashboard.cs`, `OrderDetailsForm.cs`, `InvoiceForm.cs` | Dynamic product cards, category tabs, cart, waiting number (`0001`–`0999`), QR code, invoice print/cancel | `MemoryStream` image loading, `SqlTransaction` commits, `QRCoder`, `PrintDocument` PDF output |
| **Staff Workspace** | `Forms/Staff/StaffDashboard.cs`, `StaffHome.cs`, `OrderForm.cs`, `CustomerRecordForm.cs`, `Activity_Feed.cs`, `SettingForm.cs` | Today's KPIs, order lookup, customer spend summary, real-time `OrderLogs` feed, staff profile | Embedded child forms, `Task.Run` + `Invoke` async queries, `Timer` auto-refresh, `STRING_AGG` |
| **Admin Back Office** | `Forms/Admin/AdminDashboard.cs`, `AdminHomeForm.cs`, `ManageUsersForm.cs`, `AddEditUserForm.cs`, `OrderHistoryForm.cs`, `OrderDetailsForm.cs` | Dashboard stats, recent orders, user CRUD & role filter, order history search, per-order PDF invoice | Embedded panel navigation, `DataGridView` styling, `iTextSharp` A4 invoice PDF generation |
| **Reports & Analytics** | `Forms/Admin/ReportsForm.cs`, `AnalysisForm.cs` | Period-filtered reports (`Daily`/`Weekly`/`Monthly`/`Yearly`), Excel/PDF export, 3 interactive charts | `EPPlus` (`.xlsx`), `iTextSharp` (`.pdf`), `System.Windows.Forms.DataVisualization.Charting` |
| **Data Access Layer** | `Database/DatabaseConnection.cs`, `SQL/*.sql` | Centralized SQL Server connection, query helpers, 10-table schema & bulk demo seeding | `System.Data.SqlClient` (`ExecuteQuery`, `ExecuteQueryWithParams`), `SmartOrderDB` |

---

## Architecture

```mermaid
flowchart LR
    Entry["Program.cs\n(Application Entry Point)"]
    Choice["LoginChoiceForm\n(Role Selection Hub)"]
    AdminAuth["AdminLoginForm"]
    StaffAuth["LoginForm"]
    CustAuth["CustomerLoginForm"]
    Admin["AdminDashboard\n(Home · Users · Reports · History · Analysis)"]
    Staff["StaffDashboard\n(Home · Orders · Customers · Feed · Profile)"]
    Customer["CustomerDashboard\n(Catalog · Cart · OrderDetails · Invoice)"]
    DAL["DatabaseConnection.cs\n(ADO.NET · SqlClient)"]
    DB[("SQL Server\nSmartOrderDB (10 Tables)")]
    Docs["Exports & Media\n(QRCoder · EPPlus · iTextSharp · Print to PDF)"]

    Entry --> Choice
    Choice --> AdminAuth & StaffAuth & CustAuth
    AdminAuth --> Admin
    StaffAuth --> Staff
    CustAuth --> Customer
    Staff -->|"Open Customer Mode"| CustAuth
    Admin & Staff & Customer --> DAL
    DAL <--> DB
    Admin & Customer --> Docs
```

### Technical Stack

| Layer | Technology |
| :--- | :--- |
| **Language & Runtime** | C# on **.NET Framework 4.8** (`v4.8`) |
| **UI & Charts** | Windows Forms (WinForms), **ReaLTaiizor** `3.8.1.7`, `System.Windows.Forms.DataVisualization` |
| **Database** | **Microsoft SQL Server** (`SmartOrderDB`) via `System.Data.SqlClient` |
| **QR & Document Export** | **QRCoder** `1.8.0`, **iTextSharp** `5.5.13.5` (with `BouncyCastle.Cryptography` `2.6.2`), **EPPlus** `4.5.3.3` |
| **Receipt Printing** | `System.Drawing.Printing.PrintDocument` (`Microsoft Print to PDF`) |
| **Solution & Tooling** | Visual Studio 2022 / 2026, `SmartOrderManagementSystem.slnx`, NuGet (`packages.config`) |

---

## Repository Structure

```text
SmartOrderManagementSystem/
├── assets/
│   └── logo.png                                # Smart Order System logo
├── SmartOrderManagementSystem/
│   ├── Database/
│   │   └── DatabaseConnection.cs               # Centralized SQL Server connection & query helpers
│   ├── Forms/
│   │   ├── Admin/                              # Admin back-office, CRUD, reports & charts
│   │   │   ├── AdminDashboard.cs               # Sidebar shell hosting Admin child forms
│   │   │   ├── AdminHomeForm.cs                # KPI cards, recent orders & today summary
│   │   │   ├── ManageUsersForm.cs              # User list, search & role filter
│   │   │   ├── AddEditUserForm.cs              # Add/Edit user modal dialog
│   │   │   ├── OrderHistoryForm.cs             # Searchable order history with staff/date filters
│   │   │   ├── OrderDetailsForm.cs             # Line items + iTextSharp A4 PDF invoice export
│   │   │   ├── ReportsForm.cs                  # Daily/Weekly/Monthly/Yearly Excel & PDF exports
│   │   │   └── AnalysisForm.cs                 # Revenue Line, Top Products Bar & Doughnut charts
│   │   ├── Customer/                           # Walk-in customer ordering & ticketing
│   │   │   ├── CustomerDashboard.cs            # Category menu, cart & transactional order creation
│   │   │   ├── OrderDetailsForm.cs             # Waiting number, QRCoder ticket & status updates
│   │   │   └── InvoiceForm.cs                  # Payment record & Microsoft Print to PDF receipt
│   │   ├── Login/                              # Role-based entry & authentication
│   │   │   ├── LoginChoiceForm.cs              # Startup role selector
│   │   │   ├── AdminLoginForm.cs               # Admin-only SQL login
│   │   │   ├── LoginForm.cs                    # Staff / Admin SQL login
│   │   │   └── Customer Login Form.cs          # Walk-in customer name & phone registration
│   │   └── Staff/                              # Day-to-day staff dashboard & live monitoring
│   │       ├── StaffDashboard.cs               # Navigation shell + Customer mode launcher
│   │       ├── StaffHome.cs                    # Auto-refreshing daily stats & recent activity
│   │       ├── OrderForm.cs                    # Async order tracker with STRING_AGG product list
│   │       ├── CustomerRecordForm.cs           # Customer spend & order-count summary
│   │       ├── Activity_Feed.cs                # Real-time OrderLogs monitor (500 ms refresh)
│   │       ├── SettingForm.cs                  # Logged-in staff profile viewer
│   │       └── pic/                            # 12 UI icons & background assets
│   ├── Images/                                 # 50 product .jpg photos (5 categories × 10)
│   ├── Properties/                             # Assembly info, Resources & Settings
│   ├── Reports/                                # Output placeholders (Excel/, PDF/)
│   ├── SQL/                                    # Database schema & seed scripts
│   │   ├── 1-Create_Database.sql               # Creates SmartOrderDB & 10 tables
│   │   ├── 2-Add_Users&Product_Images.sql      # Seeds roles, 5 categories, 6 users & 50 products
│   │   ├── 3-Insert_Customers.sql              # Seeds 359 sample customer records
│   │   └── 4-Demo_1K_Data.sql                  # Generates 10,000 demo orders across 2025–2026
│   ├── App.config                              # .NET Framework 4.8 runtime configuration
│   ├── packages.config                         # NuGet package dependencies
│   ├── Program.cs                              # [STAThread] entry point (LoginChoiceForm)
│   └── SmartOrderManagementSystem.csproj       # MSBuild project file
├── SmartOrderManagementSystem.slnx             # Visual Studio solution file
└── README.md
```

---

## Screenshots

<p align="center">
  <img width="96%" alt="Login Screen" src="https://github.com/user-attachments/assets/e8a2cd18-f51b-4eb4-af65-d6f7007e605d" />
</p>
<p align="center">
  <img width="48%" alt="Admin Dashboard 1" src="https://github.com/user-attachments/assets/68c834b2-cf75-4938-8cbe-448e689bf3be" />
  <img width="48%" alt="Admin Dashboard 2" src="https://github.com/user-attachments/assets/b01b3056-e046-4233-b47c-f28159a75546" />
</p>
<p align="center">
  <img width="48%" alt="Staff Dashboard" src="https://github.com/user-attachments/assets/75b9d4cc-d4c8-4e69-9130-dd4f9f16eeeb" />
  <img width="48%" alt="Customer Ordering Screen" src="https://github.com/user-attachments/assets/d5b72966-173b-4c8f-94f7-2f42a74f657f" />
</p>

---

## Getting Started

### Prerequisites
- **Windows 10 / 11** *(WinForms .NET Framework 4.8 + `Microsoft Print to PDF`)*
- **Visual Studio 2022 / 2026** with the **.NET desktop development** workload and **.NET Framework 4.8 Developer Pack**
- **Microsoft SQL Server 2017 or newer** *(required for `STRING_AGG` in `OrderForm.cs`)* + **SSMS**

### 1. Clone the Repository

```bash
git clone https://github.com/Laykimhoung/smart-order-management-system.git
```

Or download the project as a ZIP file from GitHub and extract it.

### 2. Open the Project

Open `SmartOrderManagementSystem.slnx` in **Visual Studio 2022 / 2026**.

If your project is stored somewhere else, replace this path with the correct location.

If Visual Studio shows missing package errors on first load:
- **Method 1 (Recommended):** Right-click the Solution in **Solution Explorer** → **Restore NuGet Packages**.
- **Method 2:** Go to **Tools → NuGet Package Manager → Manage NuGet Packages for Solution...** and restore/install any missing packages.

Packages used in this project (`packages.config`):
- `ReaLTaiizor` (`3.8.1.7`)
- `QRCoder` (`1.8.0`)
- `EPPlus` (`4.5.3.3`)
- `iTextSharp` (`5.5.13.5`) & `BouncyCastle.Cryptography` (`2.6.2`)

*(Database connectivity uses `System.Data.SqlClient`, built into .NET Framework 4.8.)*

### 4. Configure the Database & Connection

Complete the **Database Setup**, **Product Images Setup**, and **Database Connection** sections below, then press **`F5`** (or click **Start**) in Visual Studio.

---

## Database Setup

Open **SQL Server Management Studio (SSMS)**, connect to your SQL Server instance, and execute the 4 scripts inside `SmartOrderManagementSystem/SQL/` **in this exact order**:

| Order | SQL File | Description |
| :---: | :--- | :--- |
| **1** | `1-Create_Database.sql` | Creates `SmartOrderDB` with all 10 tables, foreign keys, and the persisted `Subtotal` computed column. |
| **2** | `2-Add_Users&Product_Images.sql` | Seeds roles, 5 categories, 6 default user accounts, and 50 products with `VARBINARY(MAX)` images. |
| **3** | `3-Insert_Customers.sql` | Inserts 359 sample customer records. |
| **4** | `4-Demo_1K_Data.sql` | *(Optional)* Generates demo orders, line items, invoices, payments, waiting numbers, and logs for testing. |

> **Important:** Run the scripts sequentially in the order listed above, and update the image paths before running script **#2** (see below).

### Product Images Setup

All 50 product `.jpg` photos are included inside `SmartOrderManagementSystem/Images/`. Before executing **`2-Add_Users&Product_Images.sql`**, update its `OPENROWSET` paths to match your local folder location.

In SSMS, press **`Ctrl + H`** (Find & Replace) and click **Replace All**:
- **Find what:** `D:SmartOrderManagementSystem\Images\`
- **Replace with:** `YourProjectPath\SmartOrderManagementSystem\Images\` *(e.g. `C:\Projects\SmartOrderManagementSystem\SmartOrderManagementSystem\Images\`)*

> **Important:** Running `2-Add_Users&Product_Images.sql` without updating the path will fail or leave product images missing in the app.

### Generate Demo Data (Optional)

`4-Demo_1K_Data.sql` generates historical sample orders for testing dashboard stats, charts, waiting numbers, and exports. You can adjust these variables at the top of the script before executing:

```sql
DECLARE @StartDate DATETIME = '2025-09-01 07:30:00';
DECLARE @EndDate   DATETIME = '2026-07-08 17:30:00';
DECLARE @MaxOrders INT      = 10000; -- e.g. set to 100 or 500 for lighter test data
```

| Variable | Description |
| :--- | :--- |
| `@StartDate` | Earliest timestamp for generated orders. |
| `@EndDate` | Latest timestamp for generated orders. |
| `@MaxOrders` | Total number of sample orders to generate. |

### Database Connection

Open `SmartOrderManagementSystem/Database/DatabaseConnection.cs` and replace the default connection string (`Server=PROTECT-ME;...`) with your SQL Server details:

**Windows Authentication:**
```csharp
private static readonly string connectionString =
    @"Server=localhost;Database=SmartOrderDB;Integrated Security=True;TrustServerCertificate=True;";
```

**SQL Server Authentication:**
```csharp
private static readonly string connectionString =
    @"Server=YOUR_SERVER_NAME;Database=SmartOrderDB;User Id=sa;Password=YOUR_PASSWORD;TrustServerCertificate=True;";
```

> **Tip:** Your server name may be `localhost`, `.\SQLEXPRESS`, or your PC name depending on your SQL Server installation. Save the file and press **`F5`** to launch.

---

## Default Accounts & Roles

Seeded by `SmartOrderManagementSystem/SQL/2-Add_Users&Product_Images.sql`:

| Role | Username | Password | Full Name | Access |
| :--- | :--- | :--- | :--- | :--- |
| **Admin** | `JH-AD-Houng` | `123` | Lay Kimhoung | Admin Dashboard & Staff Dashboard |
| **Admin** | `JH-AD-Both` | `321` | Horn Sereyboth | Admin Dashboard & Staff Dashboard |
| **Staff** | `JH-ST-Rith` | `456` | Prak Channarith | Staff Dashboard & Customer Mode |
| **Staff** | `JH-ST-Nita` | `654` | Mom Sonita | Staff Dashboard & Customer Mode |
| **Staff** | `JH-ST-Nath` | `789` | Naing Vannath | Staff Dashboard & Customer Mode |
| **Staff** | `JH-ST-Nith` | `987` | Hak Phanith | Staff Dashboard & Customer Mode |
| **Customer** | *Walk-in registration* | *None* | Name + optional phone | Customer Ordering, QR Ticket & Invoice |

> **Tip:** To place orders as a customer linked to a seeded staff account, log in as **Staff** first and click the **Customer Dashboard** launcher button inside `StaffDashboard`.

---

## Known Limitations

- **Local Connection String:** `DatabaseConnection.cs` currently targets a developer instance (`Server=PROTECT-ME`) and must be updated for your local SQL Server before running.
- **Bulk Image Seed Paths:** `SQL/2-Add_Users&Product_Images.sql` uses `OPENROWSET(BULK N'D:SmartOrderManagementSystem\Images\...')` (missing backslash after `D:` and hardcoded drive path); update the path to your local checkout before executing.
- **Order Status Naming Consistency:** Some queries check `'Completed'` (`AdminHomeForm.LoadDashboardStatistics`) while others write or filter `'Complete'` (`Customer/OrderDetailsForm.cs`, `AdminHomeForm.LoadRecentOrders`), which can cause KPI totals to diverge. (`ReportsForm` handles both with `IN ('Completed','Complete')`.)
- **Direct Customer Entry Default:** Opening `CustomerLoginForm` directly from `LoginChoiceForm` passes the hardcoded staff username `"panuth"`, which is not included in the default seed script—use the **Staff → Customer Mode** flow or insert a matching user record.
- **Educational Security Model:** Passwords in the `Users` table are stored in plain text for coursework demonstration and are not intended for production deployment.
- **Windows-Only:** Targets `.NET Framework 4.8` WinForms and relies on the Windows `Microsoft Print to PDF` printer (auto-saving receipts to `C:\Invoice`).

---

## Contributors

### 👨‍💻 Lay Kimhoung
- Project Leader & Repository Management
- Admin Module (Dashboard, Users, Reports, Order History & Analytics)

### 👩‍💻 Mom Sonita
- Staff Module (Dashboard, Orders, Customer Records, Activity Feed & Profile)

### 👨‍💻 Naing Vannath
- Customer Module (Menu Catalog, Cart, QR Order Details & Invoice Printing)

### 👨‍💻 Prak Channarith
- Login & Role Authentication Forms

### 👨‍💻 Horn Sereyboth
- Database Design & Connection Integration

### 👨‍💻 Hak Phanith
- Project Testing

------------------------------------------------------------------------

## License

This project is created for **educational purposes only** (Year 2, Semester 2 — Angkor University).

---

<div align="center">

**Smart Order Management System** — Window Application Development · **Angkor University**  
Built by **Lay Kimhoung**, **Mom Sonita**, **Naing Vannath**, **Hak Phanith**, **Horn Sereyboth** & **Prak Channarith**

</div>
