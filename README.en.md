[![PT](https://img.shields.io/badge/🇧🇷-Português-2ea44f?style=for-the-badge)](./README.md)
[![EN](https://img.shields.io/badge/🇺🇸-English-0A66C2?style=for-the-badge)](./README.en.md)

---

# 👋 Hi, I'm Flávio Carvalho

<div align="center">

### Backend Developer in training
**Java · Spring Boot · Microservices · Apache Kafka · Docker**
📍 Manaus, AM — Brazil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Flávio%20Carvalho-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/flávio-c)
[![GitHub](https://img.shields.io/badge/GitHub-FL4V10ARC-181717?logo=github&logoColor=white)](https://github.com/FL4V10ARC)
[![Email](https://img.shields.io/badge/Email-flavioarcvalho.dev@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:flavioarcvalho.dev@gmail.com)

</div>

---

## About me

I'm a software development student focused on **back-end engineering with Java and Spring Boot**. I have hands-on experience building REST APIs, designing **event-driven microservices with Apache Kafka**, working with both relational and NoSQL databases, and containerizing applications with Docker.

I'm actively looking for my first professional opportunity to apply and grow my technical skills in a real-world environment.

---

## ⭐ Featured Projects

### ⚡ [Event-Driven Order System](https://github.com/FL4V10ARC/Event-driven-order-system)

> Distributed order processing system using event-driven architecture. 4 independent microservices (Order, Payment, Inventory, Notification) communicating asynchronously through Apache Kafka topics — with zero direct calls between services.

![Java](https://img.shields.io/badge/Java%2021-orange?logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-brightgreen?logo=springboot&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

```
Client → Order Service → [Kafka: order-created]
       → Payment Service → [Kafka: payment-approved]
       → Inventory Service → [Kafka: inventory-updated]
       → Notification Service → confirmation
```

---

### 🌐 [Social Network API](https://github.com/FL4V10ARC/Social-Network-API)

> REST API for a social network built with Spring Boot and MongoDB. Manages users, posts and comments with DTO pattern, global exception handling, and custom queries by text and date range.

![Java](https://img.shields.io/badge/Java%2017-orange?logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-brightgreen?logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

```
Client → UserController → UserService → UserRepository → MongoDB
       → PostController → PostService → PostRepository → MongoDB
                                      ↘ Query by text / date range
```

---

### 🛒 [ShopBy — Web Service](https://github.com/FL4V10ARC/Web_Service)

> REST API for an e-commerce system managing users, products and orders. Layered Controller-Service-Repository architecture using JPA/Hibernate, following backend development best practices.

![Java](https://img.shields.io/badge/Java%2017-orange?logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-brightgreen?logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA%20%2F%20Hibernate-59666C?logo=hibernate&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

```
Client → UserController   → UserService   → UserRepository   → H2 Database
       → ProductController → ProductService → ProductRepository
       → OrderController  → OrderService  → OrderRepository
                                           ↘ OrderItem / Category
```

---

## 🛠️ Tech Stack

### ✅ Proficient

![Java](https://img.shields.io/badge/Java-ED8B00?logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white)
![JPA Hibernate](https://img.shields.io/badge/JPA%20%2F%20Hibernate-59666C?logo=hibernate&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20API-005571?logoColor=white)

### 📚 Currently Learning

![Microservices](https://img.shields.io/badge/Microservices-6DB33F?logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-6DB33F?logo=spring&logoColor=white)

---

## 📫 Contact

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Flávio%20Carvalho-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/flávio-c)
[![Email](https://img.shields.io/badge/Email-flavioarcvalho.dev@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:flavioarcvalho.dev@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-FL4V10ARC-181717?logo=github&logoColor=white)](https://github.com/FL4V10ARC)

</div>

---

<div align="center">
  <sub>🌿 Built with dedication in Manaus, Amazon — Brazil</sub>
</div>
