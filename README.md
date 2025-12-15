# banking-automation-python-mysql
# Objective
Build a simple banking automation system where users can create accounts, log in securely, check balance, deposit, withdraw and view transaction history using Python and MySQL.
# Tools & Technologies
Python
MySQL (or MariaDB)
mysql-connector-python / similar driver
# FeaturesCreate 
new customer accounts with unique account numbers.
Secure login using account number and password/PIN.
Deposit and withdrawal operations with balance validation.
View current balance and complete transaction history.
Store all customer and transaction data in MySQL tables.
# Implementation Details
Designed relational tables for customers and transactions (see sql/schema.sql).
Implemented CRUD operations in Python to insert, update and fetch records from the database.
Added input validation and basic error handling to prevent invalid operations.
# How to Run
Clone this repository.
Create a MySQL database and run sql/schema.sql to create required tables.
Update database connection details in src/banking_app.py.
Install dependencies from requirements.txt.
Run python src/banking_app.py and follow on-screen instructions.
# Potential Improvements
Add user interface (web or desktop).
Encrypt stored passwords.
Add admin reports for daily transactions and balances.
