# 💰 FinanceApp

> A personal expense tracker built with **ASP.NET Core MVC**, **Entity Framework Core**, and **Chart.js**.

![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet)
![EF Core](https://img.shields.io/badge/EF_Core-9.0-68217A?logo=nuget)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)

---

## 📋 Overview

FinanceApp lets you log, browse, and visualize your personal expenses. It demonstrates a complete end-to-end ASP.NET Core MVC application with a service layer, SQL Server persistence via EF Core, and a Chart.js bar chart rendered from a JSON API endpoint.

---

## ✨ Features

- 📄 View all expenses in a Bootstrap-styled table
- ➕ Add expenses via a validated form (description, amount, category, date)
- 📊 Bar chart showing total spending grouped by category
- ✅ Server-side model validation with inline error messages
- 🔌 JSON API endpoint consumed client-side by Chart.js

---
<img width="1364" height="596" alt="image" src="https://github.com/user-attachments/assets/cb79e274-866f-4a53-a7b8-245463d7f403" />

<img width="1344" height="600" alt="image" src="https://github.com/user-attachments/assets/25d2a50b-ab42-43e4-8d2d-85caf7057d9c" />

---
## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core MVC (.NET 9) |
| ORM | Entity Framework Core 9 |
| Database | Microsoft SQL Server |
| Frontend | Razor Views + Bootstrap |
| Charts | Chart.js (CDN) |

---

## 📁 Project Structure

```
FinanceApp/
├── Controllers/
│   └── ExpensesController.cs     # HTTP request handling & routing
├── Data/
│   ├── FinanceAppContext.cs       # EF Core DbContext
│   └── Service/
│       ├── IExpensesService.cs   # Service interface
│       └── ExpensesService.cs    # Business logic & data access
├── Models/
│   └── Expense.cs                # Entity model with validation
├── Views/
│   └── Expenses/
│       ├── Index.cshtml          # Expense list + Chart.js chart
│       └── Create.cshtml         # Add expense form
└── Program.cs                    # App bootstrap, DI, middleware
```

---

## 🚀 Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download)
- SQL Server (local or remote instance)
- Visual Studio 2022+ or VS Code with the C# extension

### Setup

**1. Clone the repository**

```bash
git clone https://github.com/your-username/FinanceApp.git
cd FinanceApp
```

**2. Configure the connection string**

In `appsettings.json`, update the connection string to point to your SQL Server:

```json
"ConnectionStrings": {
  "DefaultConnectionString": "Server=.;Database=FinanceApp;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

**3. Apply migrations**

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

**4. Run the app**

```bash
dotnet run
```

Navigate to `https://localhost:{port}/Expenses` to get started.

---

## 🗃 Data Model

### `Expense`

| Property | Type | Validation | Notes |
|---|---|---|---|
| `Id` | `int` | — | Primary key, auto-generated |
| `Description` | `string` | Required | What the expense was for |
| `Amount` | `double` | Required, > 0 | Value in RON |
| `Category` | `string` | Required | Used to group chart data |
| `Date` | `DateTime` | — | Defaults to `DateTime.Now` |

---

## 🔌 API Endpoint

| Method | Route | Description |
|---|---|---|
| `GET` | `/Expenses` | Renders the full expense list view |
| `GET` | `/Expenses/Create` | Renders the add expense form |
| `POST` | `/Expenses/Create` | Submits a new expense |
| `GET` | `/Expenses/GetChart` | Returns aggregated JSON for Chart.js |

**`GET /Expenses/GetChart` sample response:**

```json
[
  { "category": "Food", "total": 320.5 },
  { "category": "Transport", "total": 150.0 },
  { "category": "Utilities", "total": 210.75 }
]
```

## 🔮 Possible Improvements

- [ ] Add **Edit** and **Delete** actions to complete CRUD
- [ ] Implement **pagination** or **date-range filtering**
- [ ] Add **ASP.NET Core Identity** for user authentication
- [ ] Add a **pie chart** view for spending breakdown by percentage
- [ ] Write **unit tests** for `ExpensesService` using an EF Core in-memory provider
- [ ] Add a **monthly summary** with running totals

---
## What I learned

I've done a bit of .NET before so this project was more about pushing into things I hadn't touched yet. Entity Framework Core was the main one — I knew the basics of databases but doing it Code-First with migrations was new to me and took some getting used to. Dependency injection was something I'd heard about but never really used properly, and building this made me understand why it matters, especially when you're separating your service layer from your controller. The Chart.js part was fun because I connected it to my own /GetChart endpoint and it just worked, which was a good feeling. Not the most complex project but it covered a lot of ground and I feel more confident jumping into bigger .NET projects now.

