# ForoHub API

Este proyecto es una API REST construida con **Spring Boot 3**, diseñada como un foro donde se pueden crear, listar, actualizar y eliminar tópicos.

## 🚀 Tecnologías utilizadas
- Java 17+
- Spring Boot 3
- Maven
- Spring Data JPA
- Flyway Migration
- MySQL 8
- Spring Security
- JWT
- Lombok

## 📂 Estructura del proyecto
```
forohub/
 ├── src/
 │   ├── main/
 │   │   ├── java/com/tuusuario/forohub/
 │   │   │   ├── controller/      # Controladores REST
 │   │   │   ├── model/           # Entidades JPA y DTOs
 │   │   │   ├── repository/      # Interfaces JpaRepository
 │   │   │   ├── service/         # Lógica de negocio
 │   │   │   ├── config/          # Configuraciones (seguridad, cors, etc.)
 │   │   │   └── ForohubApplication.java
 │   │   └── resources/
 │   │       ├── application.properties
 │   │       ├── static/
 │   │       └── templates/
 │   └── test/java/com/tuusuario/forohub/
 ├── pom.xml
 └── README.md
```

## ⚙️ Configuración
1. Clona este repositorio:
   ```bash
   git clone https://github.com/tuusuario/forohub.git
   cd forohub
   ```

2. Configura la base de datos en `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/forohub
   spring.datasource.username=root
   spring.datasource.password=tu_password
   ```

3. Ejecuta el proyecto con:
   ```bash
   ./mvnw spring-boot:run
   ```

## 🛠 Endpoints iniciales
- `POST /topicos` → Crea un nuevo tópico
- `GET /topicos` → Lista todos los tópicos
- `GET /topicos/{id}` → Obtiene un tópico por ID
- `PUT /topicos/{id}` → Actualiza un tópico
- `DELETE /topicos/{id}` → Elimina un tópico

## ✨ Autor
Creado por **[KEVIN URREGO JARAMILLO ]** — Proyecto educativo con Spring Boot.
