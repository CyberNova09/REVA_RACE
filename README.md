# CampusBites – Conceptual Entity Relationship Diagram (ERD)

## 📌 Project Overview

This project is part of **DBMS Assignment 1: Building an ERD from Business Requirements**, completed as part of the DBMS and SQL Laboratory course at **REVA University, Bengaluru**.

The project focuses on conceptual data modelling for **CampusBites**, a campus food delivery application. It involves analysing business requirements, identifying entities and relationships, designing an Entity Relationship Diagram (ERD), and validating the design against all 15 business rules.

## 🎯 Objectives

- Analyse and understand the 15 business rules of CampusBites.
- Identify entities, attributes, and relationships.
- Design a conceptual ER diagram using Chen notation.
- Represent cardinality and participation constraints.
- Identify weak entities and identifying relationships.
- Model many-to-many and recursive relationships.
- Validate the ERD against the given business requirements.
- Identify ambiguities and prepare clarification questions for the business owner.

## 🛠️ Tools & Concepts Used

- **Database Management Systems (DBMS)**
- **Entity Relationship Modelling**
- **Chen Notation**
- **Conceptual Data Modelling**
- **Cardinality and Participation Constraints**
- **Weak Entities and Identifying Relationships**
- **Unary (Recursive) Relationships**
- **Many-to-Many Relationships**

## 🏗️ Entities Identified

The CampusBites ERD consists of 10 entities:

| No. | Entity | Description |
|---|---|---|
| 1 | Restaurant | Stores restaurant details such as name, location, and phone number. |
| 2 | MenuItem | Stores menu item details, including name, price, and category. |
| 3 | Customer | Stores customer information such as name, email, and phone number. |
| 4 | Address | Stores customer delivery addresses, including hostel, home, and department addresses. |
| 5 | Order | Maintains order details such as order number, date, time, and status. |
| 6 | OrderItem | Represents individual menu items within an order. It is a weak entity. |
| 7 | Rider | Stores rider information such as name, phone number, and licence number. |
| 8 | Payment | Maintains payment amount, method, and status. |
| 9 | Rating | Stores customer ratings and optional comments for orders. |
| 10 | PromoCode | Stores promotional codes and discount values. |

## 🔗 Key Relationships

The following relationships are represented in the conceptual ERD:

- **Restaurant – MenuItem:** A restaurant offers multiple menu items.
- **Customer – Address:** A customer can have multiple addresses.
- **Customer – Order:** A customer can place multiple orders.
- **Restaurant – Order:** A restaurant prepares multiple orders.
- **Order – OrderItem:** An order contains multiple order items.
- **OrderItem – MenuItem:** Each order item refers to a menu item.
- **Rider – Order:** A rider can deliver multiple orders.
- **Rider – Rider:** A rider can refer other riders through a recursive relationship.
- **Order – Rating:** An order can receive a rating.
- **Order – Payment:** Each order has exactly one payment.
- **PromoCode – Order:** A promo code can be applied to multiple orders.

## 📊 ERD Design Highlights

The conceptual ERD incorporates the following important modelling concepts:

1. **10 Entities:** Includes all major components of the CampusBites application.
2. **Attributes:** Each entity is represented with its relevant attributes.
3. **Primary/Candidate Keys:** Unique attributes such as Customer Email and Rider Licence Number are identified.
4. **Cardinality:** One-to-One (1:1) and One-to-Many (1:N) relationships are represented.
5. **Participation Constraints:** Total and partial participation are indicated using single and double lines.
6. **Weak Entity:** OrderItem is modelled as a weak entity dependent on Order.
7. **Identifying Relationship:** The contains relationship connects Order with OrderItem.
8. **Many-to-Many Relationship:** Order and MenuItem are associated through OrderItem.
9. **Recursive Relationship:** Rider has a self-referencing refers relationship.
10. **Relationship Attributes:** Quantity and price_at_time are associated with order items.

## 📁 Project Structure

```text
CampusBites-ERD/
│
├── README.md
│
├── CampusBites_ERD.png
│
└── DBMS Assignment 1 - CampusBites ERD.docx
```

*Note: Update the filenames above according to the actual files uploaded to your GitHub repository.*

## ✅ Business Rule Validation

The ERD was validated against all 15 business rules specified in the assignment.

Some important constraints include:

- Menu item categories are restricted to Starter, Main, Dessert, and Drink.
- Order statuses include Placed, Preparing, Delivered, and Cancelled.
- Customer email and rider licence number are unique.
- Each order must belong to one customer and one restaurant.
- Each order contains one or more order items.
- An order has exactly one payment.
- A rating is optional and can only be provided after delivery.
- An order can use at most one promo code.

Certain constraints, such as valid order status transitions and conditional rider assignment, require application-level or SQL-level enforcement rather than conceptual ER notation alone.

## ❓ Business Owner Clarification Questions

The following questions were identified during the modelling process:

1. Should an order containing food from multiple restaurants be automatically split into separate orders?
2. Should pending or preparing orders retain the original menu item price when restaurant prices change?
3. Can a customer reuse the same promo code across multiple orders?
4. Should an order retain a direct reference to the specific delivery address selected at checkout?

These questions help clarify business rules before moving towards logical and physical database design.

## 💡 Learning Outcomes

Through this assignment, I gained practical understanding of:

- Translating real-world business requirements into database structures.
- Identifying entities, attributes, and relationships.
- Applying Chen notation to conceptual ER modelling.
- Understanding cardinality and participation constraints.
- Modelling weak entities and recursive relationships.
- Handling many-to-many relationships using associative entities.
- Identifying ambiguities in business requirements.
- Understanding the difference between conceptual database constraints and application-level logic.

One of the key challenges was modelling the Order–MenuItem many-to-many relationship. This was resolved by introducing OrderItem as a weak entity, allowing attributes such as quantity and price_at_time to be represented appropriately.

## 👩‍💻 Author

**Tanisha Choudhary**

REVA University, Bengaluru

**Course:** DBMS and SQL Laboratory

**Assignment:** DBMS Assignment 1 – Building an ERD from Business Requirements

---

⭐ *This project demonstrates the application of conceptual database modelling principles to a real-world campus food delivery application.*
