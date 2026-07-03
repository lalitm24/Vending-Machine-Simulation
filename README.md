# 🥤 Vending Machine Management System

A console-based **Vending Machine Management System** developed in **C++** using **Object-Oriented Programming (OOP)** principles. The application simulates a real-world vending machine by allowing customers to purchase products while providing an administrator interface for inventory management and sales monitoring.

---

## 🚀 Features

### 👤 Buyer Module
- View all available products
- Add products to shopping cart
- Automatic bill calculation
- Complete checkout process
- Update inventory after purchase
- Generate purchase records

### 👨‍💼 Admin Module
- Password-protected login
- Add new products
- Update existing inventory
- Monitor sales/profit records

---

## 🛠️ Tech Stack

- **Language:** C++
- **Concepts:** Object-Oriented Programming (OOP)
- **Data Structures:** `vector`, `unordered_map`
- **File Handling:** `ifstream`, `ofstream`
- **Compiler:** g++

---

## 📂 Project Structure

```
Vending_Machine/
│── vending.cpp          # Main driver program
│── model.h              # Product, Item, Cart classes
│── buyer.h              # Buyer operations
│── owner.h              # Admin operations
│── input.txt            # Product inventory
│── profit.txt           # Sales records
│── README.md
```

---

## ⚙️ Functional Workflow

```
Start Program
      │
      ▼
Load Product Inventory
      │
      ▼
Select User Role
 ┌──────────────┐
 │              │
 ▼              ▼
Buyer         Admin
 │              │
 ▼              ▼
Browse       Login
Products
 │              │
 ▼              ▼
Add to Cart  Manage Inventory
 │              │
 ▼              ▼
Checkout    View Sales
 │
 ▼
Update Stock
 │
 ▼
Save Transaction
```

---

## 💡 OOP Concepts Used

- Classes and Objects
- Encapsulation
- Constructors
- Friend Classes
- Modular Programming

---

## 📚 Data Structures Used

| Data Structure | Purpose |
|---------------|---------|
| `vector<Product>` | Store product inventory |
| `unordered_map<int, Item>` | Shopping cart |
| `unordered_map<int,int>` | Product quantity tracking |

---

## 💾 File Management

The application stores all data using text files.

### `input.txt`
Maintains product inventory.

Example:

```
1 Coke 40 15
2 Chips 20 30
3 Biscuit 15 25
```

### `profit.txt`

Stores purchase history and sales information generated after each successful transaction.

---

## ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/Vending_Machine.git
```

### Compile

```bash
g++ vending.cpp -o vending
```

### Run

```bash
./vending
```

For Windows:

```bash
vending.exe
```

---

## 📸 Sample Menu

```
=========================
   VENDING MACHINE
=========================

1. Buyer
2. Admin
3. Exit

Enter Choice:
```

---

## 🎯 Learning Outcomes

This project helped in understanding:

- Object-Oriented Programming in C++
- STL Containers
- File Handling
- Inventory Management Systems
- Menu-driven Console Applications
- Modular Software Design

---

## 🔮 Future Improvements

- Graphical User Interface (GUI)
- Database Integration (MySQL/SQLite)
- Online Payment Gateway
- Product Search
- Receipt Generation
- Sales Analytics Dashboard
- Multi-user Authentication


