🛒 E-Commerce Order Management System (Java)
📌 Overview

This project is a Java-based E-Commerce Order Management System that simulates real-world functionalities like cart handling, order processing, payment, coupons, fraud detection, and concurrency management.

It is designed using modular architecture with separate layers for models, services, and concurrency control.

🚀 Features
🛍️ Add / Remove items from cart
📦 Order creation and tracking
💳 Payment processing
🎟️ Coupon application system
🛡️ Fraud detection mechanism
🔒 Concurrency handling using Lock Manager
📊 Order status management
📂 Project Structure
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

CartItem → Represents items in the cart
Order → Stores order details
OrderStatus → Enum for order states
Product → Product details
User → User information
🔹 Services (/service)
CartService → Handles cart operations
CouponService → Applies discounts
FraudService → Detects suspicious activities
OrderService → Manages order lifecycle
PaymentService → Processes payments
ProductService → Handles product data
🔹 Concurrency (/concurrency)
LockManager → Ensures thread safety and prevents race conditions
🔹 Main Components
Main.java → Entry point of the application
module-info.java → Defines module dependencies
⚙️ Technologies Used
Java (Core Java, OOP)
Multithreading & Concurrency
Modular Programming
▶️ How to Run
Clone the repository:
git clone <your-repo-link>
Navigate to project directory:
cd project-folder
Compile:
javac Main.java
Run:
java Main
📌 Use Cases
Learning Java backend architecture
Understanding service-layer design
Practicing concurrency handling
Preparing for coding interviews / case studies
🔮 Future Enhancements
Database integration (MySQL / MongoDB)
REST API using Spring Boot
UI integration (React / Angular)
Logging & monitoring
👨‍💻 Author

@sasidhar1029

📜 License

This project is for educational purposes.
