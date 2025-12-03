# Shop Master – Phase 3 Code Challenge (Python OOP)

This project implements a simple Shop Management Domain using Python Object-Oriented Programming.  
It demonstrates Python classes, object relationships, and aggregation methods as required in the Phase 3 Code Challenge.

---

## 🚀 Project Overview

The domain consists of four main classes:

1. **Shop**
2. **Product**
3. **Customer**
4. **Review**

These classes model the relationships between shops, the products they sell, customers that use the system, and reviews customers leave on products.

---

## 🧩 Domain Relationships

- A **Shop** has many **Products** (One-to-Many).
- A **Product** belongs to a **Shop**.
- A **Customer** can leave many **Reviews**.
- A **Review** belongs to both a **Customer** and a **Product**.
- A **Product** has many **Reviews** (One-to-Many).
- Through Reviews, **Customers** and **Products** have a Many-to-Many relationship.

---

## 📐 ERD Diagram (Text Representation)


