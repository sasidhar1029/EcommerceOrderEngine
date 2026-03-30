# 🛒 E-Commerce Order Management System (Java)

## 📌 Overview
This project is a **Java-based E-Commerce Order Management System** designed to simulate real-world backend operations of an online shopping platform.

It demonstrates core concepts like:
- Object-Oriented Programming (OOP)
- Modular Architecture
- Service Layer Design
- Concurrency Handling

The system supports cart management, order processing, payments, coupon application, and fraud detection.

---

## 🎯 Key Highlights
✔ Clean modular architecture (Model, Service, Concurrency)  
✔ Real-world backend simulation  
✔ Thread-safe operations using Lock Manager  
✔ Scalable and extendable design  

---

## 🚀 Features

### 🛍️ Cart Management
- Add items to cart  
- Remove items from cart  
- Update item quantity  

### 📦 Order Management
- Create new orders  
- Track order status  
- Manage order lifecycle  

### 💳 Payment Processing
- Simulated payment handling  
- Payment validation  

### 🎟️ Coupon System
- Apply discount coupons  
- Validate coupon eligibility  

### 🛡️ Fraud Detection
- Detect suspicious transactions  
- Prevent risky orders  

### 🔒 Concurrency Control
- Thread-safe operations  
- Prevent race conditions using Lock Manager  

### 📊 Order Status Tracking
- Enum-based status handling (e.g., CREATED, PAID, SHIPPED, DELIVERED)

---

## 📂 Project Structure
/concurrency
LockManager.java

/model
CartItem.java
Order.java
OrderStatus.java
Product.java
User.java

/service
CartService.java
CouponService.java
FraudService.java
OrderService.java
PaymentService.java
ProductService.java

Main.java
module-info.java


---


---

## 🧠 Module Explanation

### 🔹 Models (`/model`)
These classes represent the core entities of the system:

- **CartItem** → Represents items in the shopping cart  
- **Order** → Stores order details and summary  
- **OrderStatus** → Enum defining order states  
- **Product** → Product information (price, name, etc.)  
- **User** → User details  

---

### 🔹 Services (`/service`)
Business logic is handled here:

- **CartService** → Manages cart operations  
- **CouponService** → Applies and validates coupons  
- **FraudService** → Detects fraudulent activity  
- **OrderService** → Handles order processing  
- **PaymentService** → Processes payments  
- **ProductService** → Manages product catalog  

---

### 🔹 Concurrency (`/concurrency`)
- **LockManager** → Ensures thread-safe operations and prevents race conditions  

---

### 🔹 Main Components
- **Main.java** → Entry point of the application  
- **module-info.java** → Defines module dependencies  

---

## ⚙️ Technologies Used
- **Java (Core Java)**
- **Object-Oriented Programming (OOP)**
- **Multithreading & Concurrency**
- **Modular Programming**

---

## ▶️ How to Run

### 1️⃣ Clone the repository
```bash
git clone <your-repo-link>
2️⃣ Navigate to project folder
cd project-folder
3️⃣ Compile the program
javac Main.java
4️⃣ Run the application
java Main
📌 Sample Workflow
User adds products to cart
Applies coupon (optional)
Proceeds to checkout
Fraud check is performed
Payment is processed
Order is created and status updated
📌 Use Cases
Practice Java backend development
Learn service-layer architecture
Understand concurrency in real systems
Prepare for coding interviews (TCS NQT, product companies)
🔮 Future Enhancements
🔗 Database integration (MySQL / MongoDB)
🌐 REST API using Spring Boot
🎨 Frontend integration (React / Angular)
📊 Logging & Monitoring
🔐 Authentication & Authorization
💡 Learning Outcomes

After completing this project, you will understand:

How real-world backend systems are structured
How to separate concerns using layers
How to handle concurrency safely
How services interact in an application
👨‍💻 Author

Sasidhar Reddy
GitHub: @sasidhar1029

📜 License

This project is for educational purposes only.

