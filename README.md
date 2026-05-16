# Bank Account Management System

## Overview
The **Bank Account Management System** is a mini project developed in **C programming** using **Random Access File Handling**. The system is designed to manage customer bank account records efficiently by storing data in a binary file (`credit.dat`). It allows users to create, update, delete, search, and manage customer account information.

The project demonstrates the practical implementation of **structures, functions, file handling, and random-access techniques** in C programming.

---

## Features

### Existing Features
- **Add New Account** – Create a new customer account with account number, name, and balance.
- **Update Account** – Modify account balance through transactions.
- **Delete Account** – Remove an account from the system.
- **Generate Text File** – Create a formatted text file (`accounts.txt`) for printing account details.

### Added Features
- **Search Account** – Find a customer account using account number.
- **Display All Accounts** – View all active customer records.
- **Total Balance Calculation** – Calculate the total balance of all active accounts.
- **Count Active Accounts** – Count the number of valid customer accounts.
- **Transfer Money** – Transfer funds between customer accounts.

---

## Technologies Used
- **Programming Language:** C
- **Concepts:** Structures, Functions, File Handling
- **File Handling Techniques:** `fread()`, `fwrite()`, `fseek()`, `rewind()`
- **Compiler:** GCC / Code::Blocks / Dev-C++ / VS Code

---

## Project Structure

```text
miniProjectSourceCode/
│── bank.c          # Main source code
│── create.c        # File initialization program
│── credit.dat      # Binary file for storing records (generated)
│── accounts.txt    # Formatted text output (generated)
│── README.md       # Project documentation
