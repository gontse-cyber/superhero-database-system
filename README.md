# 🦸 Superhero Database System

A Windows desktop application built with **C# and Windows Forms (.NET Framework 4.7.2)** as a second-year university group project. The system allows an admin to manage a database of superheroes — adding, updating, deleting, and viewing statistics — using a flat-file storage approach with a layered architecture.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Data Format](#data-format)
- [Contributors](#contributors)

---

## Project Overview

The Superhero Database System is a CRUD desktop application that manages superhero records. Superheroes are ranked and assigned threat levels based on their exam scores. Admin login is required to access the system. All data is persisted in plain text files.

---

## Architecture

The project follows a **3-Layer Architecture**:

```
┌─────────────────────────┐
│    Presentation Layer   │  Windows Forms UI (Login, Main, Add, Update, Delete, Summary)
├─────────────────────────┤
│      Logic Layer        │  Business logic — ranking, threat level, ID generation, statistics
├─────────────────────────┤
│    Database Layer       │  File I/O — reads and writes to flat .txt files
└─────────────────────────┘
```

This separation of concerns keeps the UI, business rules, and data access independently maintainable.

---

## Features

- **Admin Login** — Credentials validated against `Admin.txt`
- **Add Superhero** — Input hero details; rank and threat level are auto-calculated
- **View All Superheroes** — Displays all heroes from the database
- **Update Superhero** — Modify any field of an existing hero by ID; rank/threat level recalculate automatically
- **Delete Superhero** — Remove a hero from the database by ID
- **Summary Statistics** — View total heroes, average exam score, and rank/threat level distribution in a data grid

---

## Tech Stack

| Technology | Purpose |
|---|---|
| C# | Primary language |
| .NET Framework 4.7.2 | Runtime |
| Windows Forms | Desktop UI |
| Plain text files (.txt) | Data persistence |
| Visual Studio | IDE |

---

## Getting Started

### Prerequisites

- Windows OS
- Visual Studio 2019 or later
- .NET Framework 4.7.2

### Running the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/superhero-database-system.git
   ```

2. Open `PRG282_Project.sln` in Visual Studio.

3. Ensure `Admin.txt` and `SuperherosList.txt` are present in the build output directory (`bin/Debug/`). The app reads from and writes to these files at runtime.

4. Build and run the solution (`F5` or `Ctrl+F5`).

### Default Admin Credentials

Admin accounts are stored in `Admin.txt` in the format `username|password`. Sample accounts included in the project:

```
Darryl|Darryl@559
Stacey|Stacey1234
```

> ⚠️ Passwords are stored in plain text. This is an academic project and is not intended for production use.

---

## Project Structure

```
PRG282_Project/
│
├── Database_Layer/
│   ├── Superhero.cs         # Superhero model + all file I/O (CRUD operations)
│   └── Admin.cs             # Admin authentication via file lookup
│
├── Logic_Layer/
│   └── Calculations.cs      # Rank calculation, threat level mapping,
│                            # ID generation, summary statistics
│
├── Presentation_Layer/
│   ├── Info.cs              # Intermediary between UI and data layer
│   ├── Login.cs             # Login form logic
│   ├── Main.cs              # Main dashboard navigation
│   ├── addHero.cs           # Add hero form logic
│   ├── Update.cs            # Update hero form logic
│   ├── Delete.cs            # Delete hero form logic
│   ├── Summary.cs           # Statistics display form
│   └── Superheros.cs        # View all heroes form
│
├── Program.cs               # Application entry point
└── PRG282_Project.sln       # Visual Studio solution file
```

---

## Data Format

### SuperherosList.txt

Each superhero is stored as a single pipe-delimited line:

```
ID|Name|Age|SuperPower|Gender|ExamScore|Ranking|ThreatLevel
```

**Example:**
```
758|The Flash|32|SuperSpeed|Male|80|A-Rank|Midterm Madness
```

### Ranking System

Rankings and threat levels are automatically calculated from a superhero's exam score:

| Exam Score | Rank | Threat Level |
|---|---|---|
| 81 – 100 | S-Rank | Finals Week |
| 61 – 80 | A-Rank | Midterm Madness |
| 41 – 60 | B-Rank | Group Project Gone Wrong |
| 0 – 40 | C-Rank | Pop Quiz |

---

## Contributors

This was a collaborative second-year university group project (PRG282).

My focus area: Backend — Database layer, logic layer, data persistence, business rules

---

## Academic Context

- **Module:** PRG282 (Programming)
- **Year:** 2nd Year
- **Type:** Group Project
- **Language:** C# / .NET Framework
