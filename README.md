[![PT](https://img.shields.io/badge/🇧🇷-Português-2ea44f?style=for-the-badge)](./README.md)
[![EN](https://img.shields.io/badge/🇺🇸-English-0A66C2?style=for-the-badge)](./README.en.md)

---

# 👋 Olá, sou Flávio Carvalho

<div align="center">

### Desenvolvedor Backend em formação
**Java · Spring Boot · Microservices · Apache Kafka · Docker**
📍 Manaus, AM — Brasil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Flávio%20Carvalho-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/flávio-c)
[![GitHub](https://img.shields.io/badge/GitHub-FL4V10ARC-181717?logo=github&logoColor=white)](https://github.com/FL4V10ARC)
[![Email](https://img.shields.io/badge/Email-flavioarcvalho.dev@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:flavioarcvalho.dev@gmail.com)

</div>

---

## Sobre mim

Sou estudante de desenvolvimento de software com foco em **back-end usando Java e Spring Boot**. Tenho experiência prática na construção de APIs REST, arquitetura de **microservices com comunicação assíncrona via Apache Kafka**, modelagem com bancos relacionais e NoSQL, e containerização com Docker.

Busco minha primeira oportunidade profissional para aplicar e expandir meu conhecimento técnico em um ambiente real.

---

## ⭐ Projetos em Destaque

### ⚡ [Event-Driven Order System](https://github.com/FL4V10ARC/Event-driven-order-system)

> Sistema distribuído de processamento de pedidos com arquitetura orientada a eventos. 4 microservices independentes (Order, Payment, Inventory, Notification) comunicando-se de forma assíncrona via Apache Kafka — sem nenhuma chamada direta entre serviços.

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

> API REST para rede social com Spring Boot e MongoDB. Gerenciamento de usuários, posts e comentários com padrão DTO, tratamento global de exceções e queries personalizadas por texto e intervalo de datas.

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

> API REST para sistema de e-commerce com controle de usuários, produtos e pedidos. Arquitetura em camadas Controller-Service-Repository com JPA/Hibernate, seguindo boas práticas de desenvolvimento backend.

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

## 🛠️ Tecnologias

### ✅ Em uso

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

### 📚 Aprendendo

![Microservices](https://img.shields.io/badge/Microservices-6DB33F?logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-6DB33F?logo=spring&logoColor=white)

---

## 📫 Contato

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Flávio%20Carvalho-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/flávio-c)
[![Email](https://img.shields.io/badge/Email-flavioarcvalho.dev@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:flavioarcvalho.dev@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-FL4V10ARC-181717?logo=github&logoColor=white)](https://github.com/FL4V10ARC)

</div>

---

<div align="center">
  <sub>🌿 Feito com dedicação em Manaus, Amazônia — Brasil</sub>
</div>
