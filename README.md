#  Smart Bank App – Core Banking System (CBS)

##  Overview

This project is a simplified **Core Banking System (CBS)** designed to demonstrate how banking operations are managed in a centralized system. It supports customer management, account handling, financial transactions, and audit logging.

The system is developed using:

* PHP (Backend)
* MySQL (Database)
* HTML, CSS, JavaScript (Frontend)

---

##  Features

### 👥 Customer Management

* Add new customers
* View all customers

###  Account Management

* Create bank accounts
* View account details

###  Transactions

* Deposit money
* Withdraw money
* Transfer funds between accounts

###  Authentication

* Admin login system
* Secure access control

###  Audit Logs

* Tracks all operations
* Helps maintain transaction integrity

---

## 🔑 Login Credentials

| Role  | Username | Password |
| ----- | -------- | -------- |
| Admin | admin    | password |

---

##  Project Structure

```
cbs-project/
│
├── index.php
├── login.php
├── db_connect.php
│
├── customer_create.php
├── customer_list.php
│
├── account_create.php
├── accounts_list.php
│
├── deposit.php
├── withdrawal.php
├── transfer.php
│
├── audit_logs.php
│
├── assets/
│   ├── css/
│   └── js/
```

---

##  Technologies Used

* PHP
* MySQL
* HTML5
* CSS3
* JavaScript
* XAMPP Server

---

## ⚙️ How to Run the Project

1. Install XAMPP
2. Copy project folder to:

   ```
   C:\xampp\htdocs\
   ```
3. Start Apache and MySQL
4. Open browser and go to:

   ```
   http://localhost/cbs-project/
   ```
5. Import database using phpMyAdmin

---

## 🔄 Transaction Control (TCL)

This project demonstrates:

* **COMMIT** → Save transaction permanently
* **ROLLBACK** → Undo transaction on error
* **SAVEPOINT** → Partial rollback

---




This project is for educational purposes only.
