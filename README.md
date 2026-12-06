# 🍽️ RestrantAPP

<p align="center">
  <strong>A console-based restaurant ordering system built with C# and object-oriented programming.</strong>
  <br />
  A learning project focused on OOP fundamentals, generic repositories, input validation, and order management.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-.NET%209-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 9" />
  <img src="https://img.shields.io/badge/Interface-Console-222222?style=for-the-badge&logo=windows-terminal&logoColor=white" alt="Console application" />
  <img src="https://img.shields.io/badge/Architecture-OOP-0A7EA4?style=for-the-badge" alt="OOP" />
  <img src="https://img.shields.io/badge/Storage-In--Memory-orange?style=for-the-badge" alt="In-memory storage" />
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-getting-started">Getting started</a> •
  <a href="#-project-status">Project status</a>
</p>

---

## 📖 About

**RestrantAPP** is a C# console application that simulates the core workflow of a restaurant ordering system. It allows users to manage clients, restaurants, admins, meals, and orders through an interactive menu.

The project was built to practice object-oriented programming concepts and organize application logic using reusable classes and a generic repository pattern.

> **Project scope:** This is an educational console application, not a production-ready restaurant platform. Data is held in memory and is reset when the application exits.

## ✨ Features

| Area | Capabilities |
|---|---|
| 👤 Clients | Add, search, edit, and delete client records |
| 🏪 Restaurants | Add, search, edit, and delete restaurant records |
| 🛡️ Admins | Add, search, edit, and delete admin records |
| 🍔 Menu | Seed default meals, add meals, and display the menu |
| 🧾 Orders | Create, search, edit, and delete orders |
| 🔄 Order status | Change an order to Approved or Rejected |
| 🧮 Pricing | Calculate order total from meal price × quantity |
| ✅ Validation | Validate names, emails, phone numbers, prices, and required input |

## 🧰 Tech Stack

- **Language:** C#
- **Platform:** .NET 9
- **Application type:** Console application
- **Design concepts:** OOP, inheritance, abstraction, encapsulation, polymorphism
- **Data access:** Generic repository pattern
- **Storage:** In-memory collections
- **External packages:** None required by the project

## 🏗️ Architecture

The application is organized around user, meal, and order models, with repository classes responsible for in-memory data operations.

```mermaid
flowchart TD
    A["Program.cs<br/>Console UI"] --> B["InputHelper<br/>Read and retry input"]
    B --> C["ValidationHelper<br/>Validate values"]
    A --> D["Domain classes"]
    D --> U["CLSUsers"]
    U --> C1["CLSClint"]
    U --> R1["CLSRestrant"]
    U --> AD["CLSAdmin"]
    D --> M["CLSMeal"]
    D --> O["CLSOrder"]
    A --> RP["Generic repositories"]
    RP --> CR["Client repository"]
    RP --> RR["Restaurant repository"]
    RP --> AR["Admin repository"]
    RP --> MR["Meal repository"]
    RP --> OR["Order repository"]
```

### Main domain relationships

- `CLSUsers` is the abstract base class for clients, restaurants, and admins.
- `CLSMeal` represents a meal and its restaurant association.
- `CLSOrder` represents an order, its details, total price, and status.
- `IRepositry<T>` defines the common repository operations implemented by the concrete repositories.

### Application flow

```mermaid
flowchart TD
    A([Start]) --> B["Seed default meals"]
    B --> C["Display main menu"]
    C --> D{"Choose an action"}
    D --> E["Manage clients"]
    D --> F["Manage restaurants"]
    D --> G["Manage admins"]
    D --> H["Manage orders"]
    D --> I["Manage meals"]
    D --> J([Exit])
    E --> C
    F --> C
    G --> C
    H --> C
    I --> C
```

For a more detailed explanation of class responsibilities and workflows, see [Architecture Documentation](docs/ARCHITECTURE.md).

## 📂 Project Structure

```text
Project-OOP-CSharp/
├── RestrantAPP/
│   ├── Program.cs
│   └── Classes/
│       ├── CLSUsers.cs
│       ├── CLSClint.cs
│       ├── CLSRestrant.cs
│       ├── CLSAdmin.cs
│       ├── CLSMeal.cs
│       ├── CLSOrder.cs
│       ├── IRepositry.cs
│       ├── EmpClintRepositry.cs
│       ├── EmpRestrantRepositry.cs
│       ├── EmpAdminRepositry.cs
│       ├── EmpMealRepositry.cs
│       ├── EmpOrderRepositry.cs
│       ├── ValidationHelper.cs
│       └── InputHelper.cs
├── docs/
│   └── ARCHITECTURE.md
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- Git
- Visual Studio 2022 or Visual Studio Code (optional)

### Clone the repository

```bash
git clone https://github.com/AbdullahMandour/Project-OOP-CSharp.git
cd Project-OOP-CSharp
```

### Run the application

From the repository root:

```bash
dotnet run --project RestrantAPP/RestrantAPP.csproj
```

## 🧪 Example workflow

The application seeds a few default meals for restaurant ID `100`. To try a basic order flow:

1. Run the application.
2. Select **1** and register a client.
3. Select **2** and register a restaurant using ID **100**.
4. Select **14** and create an order using the client and restaurant IDs.
5. Select **18** to change the order status.

The menu displays the available actions and prompts for the required information.

## 🛡️ Validation and security notes

The current application validates input format, including email format, Egyptian-style phone numbers (11 digits starting with `01`), and a minimum password length of 8 characters.

**Important security limitation:** passwords are currently stored as plain text in application objects. The `Login` method performs a direct string comparison, and there is no complete login flow, password hashing, database-backed identity, session management, JWT, or authorization layer. Do not use real credentials or sensitive personal data with this educational project.

## 🗺️ Project Status

This repository is an evolving learning project. The following items are planned improvements, not implemented features:

- [ ] Persist data using SQL Server or SQLite.
- [ ] Implement password hashing and secure credential verification.
- [ ] Build a complete authentication flow for each user type.
- [ ] Add role-based authorization for protected operations.
- [ ] Support multiple meals in a single order.
- [ ] Add automated unit tests.
- [ ] Refactor spelling inconsistencies in existing class and member names.

## 🎯 Learning Outcomes

The project provides hands-on practice with:

- Abstract classes and inheritance
- Encapsulation through properties and validation
- Polymorphism and method overriding
- Generic interfaces and repositories
- Collections and CRUD operations
- Input validation and exception handling
- Modeling relationships between application entities

## 👨‍💻 Author

**Abdullah Mandour**

- GitHub: [@AbdullahMandour](https://github.com/AbdullahMandour)

---

<p align="center">
  <sub>Built with C# as part of a continuous journey in software engineering.</sub>
</p>
