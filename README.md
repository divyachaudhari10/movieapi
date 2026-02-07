🎬 Movie API – Spring Boot

A simple RESTful Movie API built using Spring Boot.  
This project allows users to create, view, and manage movie details using HTTP requests.

---

📌 Project Description

This Movie API is a backend application developed using Spring Boot.  
It provides REST endpoints to perform basic CRUD operations on movie data such as:
- Movie name
- Description
- Genre

The project is designed for learning and interview preparation purposes.

---

🛠️ Tech Stack

- Java
- Spring Boot
- Maven
- REST API
- Git & GitHub
- VS Code

---

✨ Features

- Add a new movie
- Get movie details by ID
- RESTful API architecture
- JSON request and response
- Proper HTTP status codes

---

🔗 API Endpoints

### ➤ Add Movie
**POST** `/movies`

**Request Body:**
```json
{
  "id": 1,
  "name": "Inception",
  "description": "Sci-fi movie",
  "genre": "Science Fiction"
}
```

➤ Get Movie By ID
GET /movies/{id}

Response:
```json
{
  "id": 1,
  "name": "Inception",
  "description": "Sci-fi movie",
  "genre": "Science Fiction"
}
```

▶️ How to Run the Project (VS Code)
- Clone the repository:
  ```bash
    git clone https://github.com/divyachaudhari10/movieapi.git
   ```
- Open the project in VS Code
- Make sure Java and Maven are installed
- Run the application:
 ```bash
   mvn spring-boot:run
 ```
- OR
  Open MovieapiApplication.java and click ▶ Run
  Application will start on:
  http://localhost:8080

---

🧪 Testing the API
You can test APIs using:
- Postman
- Thunder Client (VS Code extension)
- Browser (for GET requests)


---


🚀 Future Improvements:
- Connect with database (MySQL)
- Add PUT and DELETE APIs
- Add validation and exception handling
- Implement DTOs
- Add Swagger documentation


---


👩‍💻 Author:
Divya Chaudhari
GitHub: https://github.com/divyachaudhari10


---


📤 Push to GitHub:
  - Run these commands:
   ```bash
     git add README.md
     git commit -m "Final README for Movie API project"
   git push
   ```
