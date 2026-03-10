#  TP7 - Student Management API avec Spring Boot & Swagger

> Application REST complète de gestion d'étudiants développée avec Spring Boot, documentée avec Swagger (springdoc-openapi).

---

##  Objectifs

#### - Créer une API REST complète avec Spring Boot
#### - Mettre en place une architecture en couches (Entity → Repository → Service → Controller)
#### - Connecter l'application à une base de données MySQL via Spring Data JPA
#### - Écrire des tests unitaires avec JUnit 5 et Mockito
#### - Documenter et tester l'API avec Swagger UI

---

##  Technologies utilisées


#### Java 
#### -  Spring Boot 
#### -   Spring Data JPA
#### -   MySQL 
#### -   springdoc-openapi
#### -   JUnit 5 
#### -   Mockito
#### -   Maven 

---

## 📁 Structure du projet

 <img width="1460" height="887" alt="image" src="https://github.com/user-attachments/assets/c1907e64-7ee9-42be-b01d-cdf8d68711bc" />

<img width="1458" height="848" alt="image" src="https://github.com/user-attachments/assets/60e0f996-01f0-496a-ba6a-df95912c6700" />

---



##  Testes des endpoints REST :

###  POST (ajout étudiant) :
![WhatsApp Image 2026-03-10 at 11 51 44](https://github.com/user-attachments/assets/3084c3ec-a212-463b-b728-8f68c26b0e99)

### GET all (liste étudiants) :

![WhatsApp Image 2026-03-10 at 12 06 31](https://github.com/user-attachments/assets/367beefa-cc33-46c9-81a1-cad84eb0647d)

### DELETE :

![WhatsApp Image 2026-03-10 at 12 12 18](https://github.com/user-attachments/assets/4e84a595-2931-40eb-97c9-25302b3cd6c6)

### GET count :

![WhatsApp Image 2026-03-10 at 12 13 57](https://github.com/user-attachments/assets/b4dc4474-4e8a-427b-9b0a-585fe83a1274)

###  GET byYear :

![WhatsApp Image 2026-03-10 at 12 15 37](https://github.com/user-attachments/assets/10a8a05f-5138-4067-b86a-35daa0929e18)



---

## Swagger UI

Accéder à la documentation interactive :
```
http://localhost:8081/swagger-ui/index.html
```
![WhatsApp Image 2026-03-10 at 13 52 13](https://github.com/user-attachments/assets/66628c15-8a82-4c48-92b4-65a7c51825b5)

![WhatsApp Image 2026-03-10 at 13 52 58](https://github.com/user-attachments/assets/72bdc6d7-4942-454c-938d-a1638496861f)


#### Documentation interactive générée automatiquement, permettant de visualiser et tester tous les endpoints REST directement depuis le navigateur.



---

##  Architecture

Client HTTP → Controller → Service → Repository → MySQL


---

##  Conclusion

#### Ce projet démontre la mise en place complète d'une API REST Spring Boot avec une architecture en couches propre, une documentation automatique via Swagger, et des tests unitaires fiables avec JUnit 5 et Mockito.

---

> Projet réalisé dans le cadre du **TP7 - Développement JakartaEE : Spring**
