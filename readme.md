# 🚀 TP4 - API REST avec Express JS & SQLite + Sécurité Keycloak

## 📌 Description

Ce projet consiste à développer une API RESTful avec :

* Node.js
* Express.js
* SQLite3

L'API permet de gérer une liste de personnes (CRUD) avec une sécurisation via Keycloak (OAuth 2.0).

Ce TP a été réalisé dans le cadre du module **SOA et Microservices**.

---

## 🛠️ Installation

```bash
npm install
node index.js
```

Serveur lancé sur :

```
http://localhost:3000
```

---

## 📂 Structure du projet

* `index.js` → Routes API
* `database.js` → Connexion SQLite
* `maBaseDeDonnees.sqlite` → Base de données
* `keycloak-config.json` → Configuration Keycloak
* `/screenshots` → Captures d’écran

---

## 📡 Routes API

### 🔹 GET all

```
GET /personnes
```

### 🔹 GET by ID

```
GET /personnes/:id
```

### 🔹 POST

```
POST /personnes  
Body: { "nom": "...", "adresse": "..." }
```

### 🔹 PUT

```
PUT /personnes/:id
```

### 🔹 DELETE

```
DELETE /personnes/:id
```

---

## 🧪 Tests avec Postman

### ✅ GET all

![GET ALL](screenshots/get.png)

### ✅ GET by ID

![GET by ID](screenshots/get_by_id.png)

### ✅ POST

![POST](screenshots/post.png)

### ✅ PUT

![PUT](screenshots/put.png)

### ✅ DELETE

![DELETE](screenshots/delete.png)

---

## 🔐 Sécurité avec Keycloak (OAuth 2.0)

### ▶️ Lancer Keycloak avec Docker

```bash
docker run -p 8080:8080 \
-e KEYCLOAK_ADMIN=admin \
-e KEYCLOAK_ADMIN_PASSWORD=admin \
quay.io/keycloak/keycloak:latest start-dev
```

![Docker](screenshots/Docker_execution.png)

Accès :

```
http://localhost:8080
```

---

## ⚙️ Configuration Keycloak

### 🔹 Interface Keycloak

![Keycloak Interface](screenshots/interface_keycloak.png)

### 🔹 Création du Realm

![Realm](screenshots/Create_realm.png)

### 🔹 Configuration des rôles (realm roles)

![Roles](screenshots/realm_roles.png)

---

## 🔒 Test des routes sécurisées

Les routes protégées nécessitent un token d’authentification obtenu via Keycloak.

Test effectué avec Postman en ajoutant dans les headers :

```
Authorization: Bearer <token>
```

![Secure Route](screenshots/POST_Keycloak.png)


## 🧠 Conclusion

Ce TP m’a permis de mettre en pratique les concepts des architectures RESTful et des microservices, notamment :

* La création d’une API avec Express.js
* L’intégration d’une base de données SQLite
* La manipulation des opérations CRUD
* La sécurisation des endpoints avec Keycloak (OAuth 2.0)


Ce travail m’a également permis de comprendre l’importance de la sécurité et de la documentation dans le développement des APIs modernes.

---

## 👩‍💻 Auteur

Souha Guezguez
