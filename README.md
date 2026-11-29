# 💻 OOP 1 (C++) Weekly Assignments — Complete Repository

![C++](https://shields.io)
![C](https://shields.io)
![OOP](https://shields.io)
![Status](https://shields.io)

A complete, structured repository containing all weekly C++ (and C) programming assignments for **OOP 1**, progressing from fundamental C++ syntax and control structures to advanced Object-Oriented Programming principles and persistent file handling.

---

## 📑 Table of Contents
- [Overview](#-overview)
- [Complete Weekly Curriculum & Tasks](#-complete-weekly-curriculum--tasks)
  - [Part I: Procedural C++ Fundamentals (Weeks 1–5)](#-part-i-procedural-c-fundamentals-weeks-15)
  - [Part II: Object-Oriented Programming & File I/O (Weeks 6–13)](#-part-ii-object-oriented-programming--file-io-weeks-613)
- [Key Programming Concepts Covered](#-key-programming-concepts-covered)
- [How to Compile & Run](#-how-to-compile--run)
- [Data Files for Week 13](#-data-files-for-week-13)
- [Recommended `.gitignore`](#-recommended-gitignore)
- [Author](#-author)

---

## 🔍 Overview
This repository houses clean, well-commented, and tested solutions for all **24 practical tasks** across **Weeks 1 to 13**. Each problem models a real-world scenario—including retail point-of-sale systems, payroll processing, hotel occupancy tracking, hospital staff management, banking, and file-based record storage.

---

## 📂 Complete Weekly Curriculum & Tasks

### 🔹 Part I: Procedural C++ Fundamentals (Weeks 1–5)

| Week | Topic | Tasks Implemented |
| :--- | :--- | :--- |
| **Week 1** | **C++ Basics & I/O** | • **Task 1: Mobile Phone Sales Receipt System** — Captures customer & phone purchase details, computes total sales, and formats a receipt.<br>• **Task 2: Driving Test Result Evaluation System** — Calculates theory/practical average scores and determines Pass (`>= 50`) or Fail status. |
| **Week 2** | **Control Structures** | • **Task 1: School Grading System (`if-else` ladder)** — Assigns grades (`A` through `E`) based on student exam marks.<br>• **Task 2: College Admission Decision (`nested if`)** — Evaluates age (`>= 18`) and exam score (`>= 50`) eligibility.<br>• **Task 3: Electronics Shop Simple Calculator (`switch`)** — Performs `+`, `-`, `*`, and `/` with zero-division protection. |
| **Week 3** | **Modular Functions** | • **Task 1: Manufacturing Payroll System** — Modularizes input, overtime pay, net salary (`Basic + Overtime`), and payslip printing.<br>• **Task 2: Water Billing System** — Computes consumption bills and applies a 10% discount for usage above 100 units. |
| **Week 4** | **Iteration & Loops** | • **Task 1: Employee Bonus System (`for` loop)** — Processes 5 employees and computes a 5% bonus and total salary.<br>• **Task 2: Savings Withdrawal System (`while` loop)** — Processes repeated withdrawals until balance reaches zero or insufficient funds occur.<br>• **Task 3: Password Verification System (`do-while` loop)** — Enforces credential authentication until valid login details are entered. |
| **Week 5** | **1D, 2D & 3D Arrays** | • **Part 1 (1D Array): Weekly Revenue Tracker** — Tracks 7-day hotel revenue (`revenue[7]`) to compute weekly total and daily average.<br>• **Part 2 (2D Array): Single-Branch Room Occupancy** — Simulates 5 floors × 10 rooms (`occupancy[5][10]`) and reports occupied/vacant counts per floor.<br>• **Part 3 (3D Array): Multi-Branch Chain Occupancy** — Aggregates occupied rooms across 3 hotel branches (`chain[3][5][10]`). |

---

### 🔹 Part II: Object-Oriented Programming & File I/O (Weeks 6–13)

| Week | Topic | Tasks Implemented |
| :--- | :--- | :--- |
| **Week 6** | **Classes & Objects** | • **Task 1: Library Book Management System** — `Book` class tracking title, author, available copies, and borrowing updates.<br>• **Task 2: Student Fee Management System** — `Student` class handling fee payments and remaining balance status. |
| **Week 8** | **Constructors & Destructors** | • **Task 1: Bank Account System** — `BankAccount` class automating creation messages via constructor and closure alerts via destructor.<br>• **Task 2: Hotel Room Booking System** — `RoomBooking` class automating reservation confirmation and room release cleanup. |
| **Week 9** | **Inheritance** | • **Task 1: School Management System** — `Student` class inheriting shared attributes/methods from base class `Person`.<br>• **Task 2: Vehicle Fleet System** — `Car` class extending base class `Vehicle` with door count and engine capacity. |
| **Week 10** | **Polymorphism** | • **Task 1: Mobile Money Payment System (Compile-Time)** — Overloaded `processPayment()` methods for Cash, Card, and Mobile Money.<br>• **Task 2: Shape Drawing System (Runtime)** — Base `Shape` pointer invoking overridden `draw()` methods on `Circle`, `Rectangle`, and `Triangle`. |
| **Week 11** | **Encapsulation** | • **Task 1: Employee Data Protection System** — Protects `private` salary records and computes net salary with a 10% allowance.<br>• **Task 2: Student Fee Security System** — Secures `private` fee balances behind validated public payment interfaces. |
| **Week 12** | **Abstraction** | • **Task 1: Hospital Management System** — Abstract `MedicalStaff` class with pure virtual `calculateSalary()` implemented by `Doctor` and `Nurse`.<br>• **Task 2: Shape Area System** — Abstract `Shape` class enforcing pure virtual `calculateArea()` for `Circle` ($\pi r^2$) and `Rectangle` ($\text{Length} \times \text{Width}$). |
| **Week 13** | **File Handling (C++ & C)** | • **Task 1: Library Borrowed Books Tracker (`C++`)** — Appends daily book titles to `borrowed_books.txt` without overwriting existing records.<br>• **Task 2: University Exam Results Reader (`C++`)** — Reads binary `Student` struct records from `results.dat` (`ios::binary`).<br>• **Task 3: Retail Daily Sales Calculator (`C`)** — Reads transactions from `sales.txt` using `FILE*` pointers and computes total daily sales. |

---

## 🧠 Key Programming Concepts Covered
- **Procedural Foundations:** Variables, arithmetic formulas, conditional branching (`if-else`, nested `if`, `switch`), modular functions, loops (`for`, `while`, `do-while`), and multidimensional arrays (`1D`, `2D`, `3D`).
- **Core OOP Pillars:** Encapsulation (`private`/`protected` data hiding), Single Inheritance, Compile-Time Polymorphism (Function Overloading), Runtime Polymorphism (`virtual` functions & base pointers), and Abstraction (Pure Virtual Functions `= 0`).
- **Object Lifecycle & Persistence:** Parameterized constructors, destructors, C++ file streams (`ofstream`, `ifstream`, `ios::app`, `ios::binary`), and standard C file I/O (`fopen`, `fscanf`, `fclose`).

---

## 🚀 How to Compile & Run

### Prerequisites
- **Windows:** MinGW-w64 (`g++` / `gcc`), Dev-C++, Code::Blocks, or VS Code
- **Linux / macOS:** GCC or Clang

### Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Compile any C++ task:**
   ```bash
   g++ filename.cpp -o program
   ```

3. **Run the executable:**
   - **Windows (PowerShell / CMD):**
     ```powershell
     .\program.exe
     ```
   - **Linux / macOS:**
     ```bash
     ./program
     ```

*(For **Week 13 Task 3**, compile the C program using `gcc filename.c -o sales`.)*

---

## 📄 Data Files for Week 13
Ensure these files are in the same folder as the compiled executable when testing Week 13:
- **`borrowed_books.txt`** — Created automatically and appended with each newly entered book title.
- **`results.dat`** — Binary file containing `Student` records (`name`, `regNumber`, `totalMarks`).
- **`sales.txt`** — Plain text file containing one transaction amount per line (e.g., `1500.00`).

---

## 🧹 Recommended `.gitignore`
Add a `.gitignore` file to prevent compiled executables from cluttering your repository:
```gitignore
*.exe
*.o
*.out
*.obj
.vscode/
```

---

## 👨‍💻 Author
**Manuu Kipchumba**  
- GitHub: [@manuukipchumba25-cell](https://github.com)

---

⭐ *Star this repository if you found these C++ OOP & File Handling implementations helpful!*
 


