# Paise Pataka - Expense Documenter

A colorful, responsive Indian-inspired money journal built with plain HTML, CSS and JavaScript.

## Run in VS Code
1. Extract the ZIP.
2. Open the `paise-pataka-expense-tracker` folder in VS Code.
3. Open `index.html` in a browser, or use the **Live Server** extension and click **Go Live**.

## Features
- Username/password sign-up and sign-in (local demo account).
- Add, edit and delete debit, credit, debt and lent-money entries.
- Tabs to filter each transaction type.
- INR totals and monthly entry count.
- Daily activity streak, updated when an entry is added, edited or deleted.
- Calendar highlights logged days; Sundays have a separate coral tint.
- A rotating money caption on days with no transaction.
- Responsive layout and a palette inspired by the uploaded colorful Indian architectural reference.

## Important security note
This is a front-end learning/demo project. Usernames, passwords and entries are stored in browser `localStorage`. Passwords are **not securely hashed**, and data is only available in that browser profile/device. Do not use real or sensitive financial data. For a real multi-user product, add a backend (for example Node.js + Express), a database, HTTPS, secure password hashing (Argon2/bcrypt), server-side sessions and authorization.

## Data model
Each entry stores: `title`, `amount`, `type`, `date`, `category`, `note`, and creation metadata. Activity dates are stored separately so deleting an entry still counts as a change made that day.
