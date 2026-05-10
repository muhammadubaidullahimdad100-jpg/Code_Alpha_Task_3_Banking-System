# Bank Management System 🏦

A simple console-based Bank Management System built in C++. It allows users to manage customers, accounts, deposits, withdrawals, transfers, and transaction history using a menu-driven interface.

## Short Summary

This project is a C++ banking system that demonstrates Object-Oriented Programming concepts like classes, inheritance, exception handling, file handling, and data validation. The system stores customer and account data in a local text file so the data remains available after restarting the program.

## Features ✨

- Register and remove customers
- Open and delete bank accounts
- Deposit money
- Withdraw money
- Transfer funds between accounts
- View customer and account details
- Search account by ID
- View recent transaction history
- Save and load data using `bank_data.txt`
- Basic input validation and custom exception handling

## Technologies Used

- C++
- File Handling
- Object-Oriented Programming
- Exception Handling

## Project Structure

```txt
.
├── fixed_bank.cpp
├── bank_data.txt      # Generated automatically after running the program
└── README.md
```

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
```

### 2. Compile the Code

```bash
g++ fixed_bank.cpp -o bank_app
```

### 3. Run the Program

```bash
./bank_app
```

For Windows:

```bash
bank_app.exe
```

## Main Menu Preview

```txt
----------------------------------------
   National Trust Bank
----------------------------------------
  1.  Register Customer
  2.  Remove Customer
  3.  Open Account
  4.  Delete Account
  5.  Search Account
  6.  Deposit
  7.  Withdraw
  8.  Fund Transfer
  9.  View Customer Info
  10. Transaction History
  11. List All Customers
  0.  Exit
----------------------------------------
```

## Data Storage

The program automatically creates and updates a `bank_data.txt` file. This file stores bank, customer, account, and transaction information.

## Important Notes

- Each customer can have a maximum of 5 accounts.
- The system supports a maximum of 10 customers.
- Each account stores up to 20 recent transactions.
- Initial deposit and transaction amounts must be greater than 0.

## Learning Concepts Covered 📚

- Classes and objects
- Encapsulation
- Inheritance
- Arrays of objects
- Custom exceptions
- File input/output
- Menu-driven programming

## License

This project is created for learning and academic purposes.
