# Inventory Management System

A warehouse inventory management web application built with ASP.NET Core 8 MVC on a Clean Architecture solution: products, categories, suppliers, customers, orders, shipments, delivery staff, users, stock transactions and warehouse transfers, with a live dashboard.

## Overview

The application is an internal back office for a warehouse business. Admins manage the catalog, warehouses, suppliers, users and delivery staff; managers work inside the warehouses they are assigned to; employees work with orders. Stock movement is recorded as transactions (stock in from a supplier, or a transfer between two warehouses), and the dashboard aggregates the current state of the business.

The solution is split into four projects: `IMS.Domain` (entities and enums), `IMS.Application` (DTOs, services, shared helpers, mapping, SignalR hub), `IMS.Infrastructure` (EF Core context, configurations, repositories, unit of work, migrations) and `IMS.Presentation` (MVC controllers, Razor views, wwwroot assets).

## Features

### Authentication and roles

- Cookie authentication with a login and logout flow, 30 minute sliding expiry, `HttpOnly` cookie and `SameSite=Strict`.
- Passwords hashed and verified with BCrypt.
- Inactive accounts are refused at login.
- Three roles, enforced on controllers and again inside services: `Admin`, `Manager`, `Employee`.
- A manager only sees and edits data for the warehouses they manage (products, orders, transactions and users are filtered by the warehouses linked to the logged in manager).

### Dashboard

- Counters for users, products, orders, customers, warehouses, shipments, inventory units, suppliers, categories and inventory transactions.
- Order status breakdown (delivered, pending, cancelled, shipped) with percentages.
- Revenue for confirmed and pending orders, total inventory value, new customers in the last month.
- Most stocked and least stocked product, and a count of stock rows below the product reorder level.
- Top selling product and recent transaction count.
- Live updates: the dashboard pushes data over a SignalR hub at `/dashboardHub`, and the page renders it with ApexCharts.

### Inventory

- Products: create, edit, delete, list and details, with category, price, reorder level and an active flag.
- Categories: full CRUD.
- Warehouses: full CRUD, each with an assigned manager.
- Suppliers: full CRUD plus supplier-product links.
- Customers: full CRUD with an active flag and order history.
- Inventory transactions: stock-in transactions tied to a supplier, a warehouse and a product.
- Warehouse transfers: move stock from one warehouse to another, recorded as a paired out transaction and in transaction with a transfer record linking both.
- Shipments: destination, delivery method (delivering or pickup), status (pending, in transit, delivered, cancelled), assigned delivery man, shipped and delivery dates, and a status update screen.
- Delivery staff: full CRUD with a free / busy status and an optional manager.

### Orders

- Create orders with line items (product, quantity, unit price), a customer and a warehouse.
- Status workflow: pending, confirmed, shipped, delivered, cancelled.
- List with status filter, sorting and pagination, scoped by warehouse for managers.

### Users

- Full CRUD with role assignment, managed by admins and by managers for their own scope.

### Documentation

The `Documentations` folder holds the written project material: planning and management, literature review, requirements, system analysis and design (problem statement, ER diagram, logical and physical schema, data flow and behaviour, UI/UX design, deployment and integration).

## Architecture

```
IMS.Presentation (MVC + Razor views + SignalR hub)
        │
        ▼
IMS.Application (services, DTOs, helpers, mapping)
        │
        ▼
IMS.Infrastructure (EF Core, repositories, unit of work, migrations)
        │
        ▼
IMS.Domain (entities, enums)  ◄── referenced by every layer
```

- Generic repository plus per-entity repositories behind interfaces, coordinated by a unit of work.
- `IDbContextFactory<InventoryDbContext>` is registered in `Program.cs`, so services create their own short lived context.
- One EF configuration class per entity in `IMS.Infrastructure/ConfigurationCalsses`, applied in `OnModelCreating`.
- AutoMapper profiles in `IMS.Application/Mapping`.
- A `DashboardUpdateNotifier` helper pushes dashboard changes to connected clients whenever data changes.
- Design time factory (`IMS.Infrastructure/Factories/InventoryDbContextFactory.cs`) reads the connection string from `IMS.Presentation/appsettings.json` for migrations.

## Tech Stack

- .NET 8, ASP.NET Core MVC with Razor views
- Entity Framework Core 8 (`Microsoft.EntityFrameworkCore.SqlServer` 8.0.0, `Design`/`Tools` 8.0.11 / 8.0.0)
- Cookie authentication, `Microsoft.AspNetCore.Authentication.Cookies`
- AutoMapper 14
- BCrypt.Net-Next 4.0.3 for password hashing
- SignalR for live dashboard updates
- Bootstrap 5 admin template with ApexCharts, jQuery and jQuery validation in `wwwroot`

## Project Structure

```
Inventory-Management-System/
├── IMS.Domain/
│   ├── Entities/        # Product, Category, Warehouse, WarehouseStock, Order, OrderDetail,
│   │                    # InventoryTransaction, WarehouseTransfers, Supplier, SupplierProduct,
│   │                    # Customer, Shipment, DeliveryMan, User
│   └── Enums/           # OrderStatus, ShipmentStatus, DeliveryMethod, DeliveryManStatus, TransactionType
├── IMS.Application/
│   ├── DTOs/            # request/response DTOs per area
│   ├── Services/        # service interfaces and implementations
│   ├── SharedServices/  # helpers: current user, product, order, shipment, dashboard notifier
│   ├── Hubs/            # DashboardHub
│   ├── Hashing/         # PasswordHelper (BCrypt)
│   └── Mapping/         # AutoMapper profiles
├── IMS.Infrastructure/
│   ├── Context/         # InventoryDbContext and the seeded admin user
│   ├── ConfigurationCalsses/
│   ├── Repositories/    # generic and per-entity repositories
│   ├── UnitOfWork/
│   ├── Factories/       # design time context factory
│   └── Migrations/
├── IMS.Presentation/
│   ├── Controllers/     # Account, Dashboard, Products, Category, Warehouses, Supplier,
│   │                    # Customers, Orders, Shipments, DeliveryMen, Transactions, User
│   ├── Views/           # Razor views per area
│   └── wwwroot/         # theme assets, dashboard scripts, Bootstrap and jQuery libraries
├── Documentations/      # project PDFs
└── Inventory-Management-System.sln
```

## Getting Started

### Prerequisites

- .NET 8 SDK
- SQL Server (LocalDB, Express or a full instance)
- Visual Studio 2022 or the .NET CLI with `dotnet-ef`

### 1. Clone

```bash
git clone https://github.com/Mahmoud-Saad-Noaman/Inventory-Management-System.git
cd Inventory-Management-System
```

### 2. Set the connection string

`IMS.Presentation/appsettings.json` currently uses Windows integrated security:

```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=.;Initial Catalog=InventoryDBProduction;Integrated Security=True;Encrypt=False;Trust Server Certificate=True"
}
```

Replace it with your instance. With SQL Server authentication it looks like this:

```json
"DefaultConnection": "Server=localhost;Database=InventoryDB;User Id=YOUR_USER;Password=YOUR_PASSWORD;Encrypt=False;Trust Server Certificate=True"
```

### 3. Create the database

```bash
dotnet ef database update --project IMS.Infrastructure --startup-project IMS.Presentation
```

The design time factory reads `IMS.Presentation/appsettings.json`, so run the command from the repository root.

### 4. Run

```bash
dotnet run --project IMS.Presentation
```

Open the printed URL. The default route is the dashboard, which redirects to the login page.

### 5. Sign in

The model seeds one Admin user in `IMS.Infrastructure/Context/InventoryDbContext.cs` (`SeedAdmin`). Use that account for the first login and change its password before deploying anywhere public.

A useful first setup order: create a warehouse and a manager user, then categories and products, then a stock-in transaction so the dashboard has numbers.

<!-- ## Screenshots -->

<!-- TODO: add screenshot of the dashboard -->
<!-- TODO: add screenshot of the products list -->
<!-- TODO: add screenshot of the order creation page -->
<!-- TODO: add screenshot of the transactions and transfers pages -->

## Author

Mahmoud Saad Noaman, Ahmed Bassem, Rola Tarek

<!-- ## License -->

<!-- MIT. Add the `LICENSE` file to the repository if it is missing. -->
