# 📒 ContactsWinForms

A C# **Windows Forms** application for managing contacts, built with a clean **3-tier architecture** using ADO.NET and SQL Server.

> 🎓 This project is part of the learning roadmap by **Dr. Mohammed Abu-hadhoud**
> **Course #18 — C# & Database**
> [ProgrammingAdvices.com](https://programmingadvices.com)

---

## 📌 Overview

ContactsWinForms is an evolution of the console-based contacts manager, reimagined as a full **Windows desktop application**. It provides a graphical user interface for managing contacts with support for adding, editing, deleting, and listing — all powered by the same 3-tier architecture backed by SQL Server.

---

## 🏗️ Architecture

The project follows a **3-Tier Architecture**:

```
┌──────────────────────────────────────────┐
│     Presentation Layer                   │
│     ContactsPresentationLayer            │
│     (frmListContacts / frmAddEditContact)│
└─────────────────┬────────────────────────┘
                  │
┌─────────────────▼────────────────────────┐
│     Business Logic Layer                 │
│     ContactsBussinessLayer               │
│     (clsContact.cs / clsCountry.cs)      │
└─────────────────┬────────────────────────┘
                  │
┌─────────────────▼────────────────────────┐
│     Data Access Layer                    │
│     ContactsDataAccessLayer              │
│     (ContactData.cs / CountryData.cs)    │
└──────────────────────────────────────────┘
```

| Layer | Project | Responsibility |
|---|---|---|
| Presentation | `ContactsPresentationLayer` | Windows Forms UI (forms, controls, events) |
| Business | `ContactsBussinessLayer` | Business rules, mode management (Add/Update) |
| Data Access | `ContactsDataAccessLayer` | SQL Server queries via ADO.NET |

---

## 🗂️ Project Structure

```
ContactsWinForms/
│
└── ContactsPresentationLayer/           # Presentation Layer (WinForms)
    ├── Program.cs                       # Entry point — launches frmListContacts
    ├── frmListContacts.cs               # Main window — lists all contacts
    ├── frmListContacts.Designer.cs      # UI layout for the list form
    ├── frmAddEditContact.cs             # Add/Edit contact form logic
    ├── frmAddEditContact.Designer.cs    # UI layout for the add/edit form
    └── Properties/                      # App resources & settings
```

> The **Business** and **Data Access** layers are shared from the `ContactsConsoleApp` project.

---

## ✨ Features

- 📋 **List all contacts** in a sortable `DataGridView`
- ➕ **Add a new contact** via a dedicated form
- ✏️ **Edit an existing contact** using a right-click context menu
- 🗑️ **Delete a contact** with a confirmation dialog
- 🖼️ **Upload a profile image** using an `OpenFileDialog`
- 🌍 **Country selection** via a dropdown populated from the database
- 🔄 **Smart form mode** — the same form handles both Add and Edit using `enMode`

---

## 🖼️ UI Components

### `frmListContacts` — Main Window

| Control | Type | Purpose |
|---|---|---|
| `dgvAllContacts` | `DataGridView` | Displays all contacts from the database |
| `frmAddNewContact` | `Button` | Opens the Add New Contact form |
| `contextMenuStrip1` | `ContextMenuStrip` | Right-click menu on a selected row |
| → Edit | `ToolStripMenuItem` | Opens the Edit form for the selected contact |
| → Delete | `ToolStripMenuItem` | Deletes the selected contact with confirmation |

### `frmAddEditContact` — Add / Edit Form

| Control | Type | Purpose |
|---|---|---|
| `lblMode` | `Label` | Shows current mode ("Add New" or "Edit Contact ID = X") |
| `lblContactID` | `Label` | Displays the contact ID (auto-assigned on add) |
| `txtFirstName` | `TextBox` | First name input |
| `txtLastName` | `TextBox` | Last name input |
| `txtEmail` | `TextBox` | Email input |
| `txtPhone` | `TextBox` | Phone number input |
| `dtpDateOfBirth` | `DateTimePicker` | Date of birth picker |
| `cbCountry` | `ComboBox` | Country dropdown (loaded from DB) |
| `txtAddress` | `TextBox` | Multiline address input |
| `pictureBox1` | `PictureBox` | Displays the contact's profile photo |
| `llOpenFileDialog` | `LinkLabel` | Opens file browser to select an image |
| `llRemoveImage` | `LinkLabel` | Clears the selected image |
| `btnSave` | `Button` | Saves the contact (Add or Update) |
| `button1` | `Button` | Closes the form |

---

## 🗃️ Database

The app connects to a **SQL Server** database named `ContactsDB`.

### `Contacts` Table

| Column | Type | Notes |
|---|---|---|
| `ContactID` | INT | Primary Key, Identity |
| `FirstName` | NVARCHAR | Required |
| `LastName` | NVARCHAR | Required |
| `Email` | NVARCHAR | Required |
| `Phone` | NVARCHAR | Required |
| `Address` | NVARCHAR | Required |
| `DateOfBirth` | DATETIME | Required |
| `CountryID` | INT | Foreign Key → Countries |
| `ImagePath` | NVARCHAR | Nullable |

### `Countries` Table

| Column | Type | Notes |
|---|---|---|
| `CountryID` | INT | Primary Key, Identity |
| `CountryName` | NVARCHAR | Required |
| `Code` | NVARCHAR | Country code (e.g. SA, AE) |
| `PhoneCode` | NVARCHAR | Dial code (e.g. 966, 971) |

---

## ⚙️ Setup & Configuration

### Prerequisites

- Visual Studio 2019+ with **.NET Framework** and **Windows Forms** workload
- SQL Server (local instance)
- SQL Server Management Studio (SSMS) — optional

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/MohammedAlrehaili/ContactsWinForms.git
   ```

2. **Set up the database**
   - Create a SQL Server database named `ContactsDB`
   - Create the `Countries` and `Contacts` tables using the schemas above
   - Populate the `Countries` table with some initial data

3. **Configure the connection string**
   In `ContactsDataAccessLayer/clsDataAccessSettings.cs`, update:
   ```csharp
   public static string ConnectionString = "Server=.;Database=ContactsDB;User Id=sa;Password=YOUR_PASSWORD;";
   ```

4. **Build and run** the solution in Visual Studio (`F5`)

---

## 💡 Key Concepts Demonstrated

- **Windows Forms (WinForms)** — forms, controls, events, and dialogs
- **3-Tier Architecture** — clean separation between UI, business logic, and data access
- **Smart dual-mode form** — one form handles both Add and Edit using an `enMode` enum
- **DataGridView binding** — contacts list auto-refreshes from a `DataTable`
- **Context menus** — right-click actions (Edit / Delete) on grid rows
- **OpenFileDialog** — native file picker for profile image selection
- **ADO.NET** — parameterized SQL queries via `SqlConnection` and `SqlCommand`

---

## 🎓 Course Reference

This project was built as part of:

| | |
|---|---|
| **Instructor** | Dr. Mohammed Abu-hadhoud |
| **Platform** | ProgrammingAdvices.com |
| **Course** | C# & Database — Course #18 |

Dr. Abu-hadhoud's roadmap provides a structured path for learning programming from the ground up through practical, real-world projects.

---

## 👨‍💻 Author

**Mohammed Alrehaili**
- GitHub: [@MohammedAlrehaili](https://github.com/MohammedAlrehaili)

---
