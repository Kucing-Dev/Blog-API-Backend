# Blog API Backend (Actix-Web + PostgreSQL)

A simple yet full‑featured **Blog REST API** built with **Rust (Actix‑Web)** and **PostgreSQL**.
This project demonstrates relational data modeling, foreign keys, and basic CRUD operations for a blog system. 
---

## 🚀 Features

* RESTful API using **Actix‑Web**
* PostgreSQL database with **foreign key relationships**
* CRUD operations for:

  * Categories
  * Posts
  * Comments
* JSON request & response
* Connection pooling with **sqlx (PgPool)**
* Environment‑based configuration using `.env`

---

## 🗂 Database Schema

```sql
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL UNIQUE
);

CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    body TEXT NOT NULL,
    category_id INTEGER REFERENCES categories(id)
);

CREATE TABLE comments (
    id SERIAL PRIMARY KEY,
    post_id INTEGER REFERENCES posts(id),
    author TEXT NOT NULL,
    content TEXT NOT NULL
);
```

### Relationships

* **Category → Posts** (One‑to‑Many)
* **Post → Comments** (One‑to‑Many)

---

## 📦 Tech Stack

* **Rust**
* **Actix‑Web 4**
* **PostgreSQL 15**
* **sqlx** (async SQL toolkit)
* **Serde** (JSON serialization)
* **dotenvy** (environment variables)

---

## ⚙️ Setup & Installation

### 1️⃣ Clone Repository

```bash
git clone <your-repo-url>
cd blog_api
```

### 2️⃣ Install Dependencies

```bash
cargo build
```

### 3️⃣ Configure Environment

Create a `.env` file:

```env
DATABASE_URL=postgres://postgres:postgres@localhost/blog_db
```

> Adjust username/password if needed.

---

### 4️⃣ Start PostgreSQL

```bash
sudo service postgresql start
```

Create database and tables (if not yet created):

```bash
sudo -u postgres psql
CREATE DATABASE blog_db;
\c blog_db
-- run schema SQL here
```

---

### 5️⃣ Run the Server

```bash
cargo run
```

Server will start at:

```
http://127.0.0.1:8080
```

---

## 📡 API Endpoints

### Root

```
GET /
```

Response:

```
Blog API is running 🚀
```

---

### 📁 Categories

#### Get all categories

```
GET /categories
```

Response:

```json
[
  { "id": 1, "name": "Rust" }
]
```

#### Create category

```
POST /categories
```

Body:

```json
{
  "name": "Technology"
}
```

---

### 📝 Posts

#### Get all posts

```
GET /posts
```

#### Create post

```
POST /posts
```

Body:

```json
{
  "title": "Learning Actix‑Web",
  "body": "Actix‑Web is a powerful Rust framework",
  "category_id": 1
}
```

---

### 💬 Comments

#### Get all comments

```
GET /comments
```

#### Add comment

```
POST /comments
```

Body:

```json
{
  "post_id": 1,
  "author": "Nisa",
  "content": "Great explanation!"
}
```

---

## 🧪 Test with curl

### Create a category

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"name":"Rust"}' http://localhost:8080/categories
```

### Create a post

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"title":"Actix Rocks","body":"It\'s blazing fast.","category_id":1}' \
http://localhost:8080/posts
```

### Add a comment

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"post_id":1,"author":"Alice","content":"Love it!"}' \
http://localhost:8080/comments
```

---

## 📁 Project Structure

```
src/
├── main.rs
├── models/
├── handlers/
└── db.rs
```

---

## 🔮 Future Improvements

* JOIN queries (Posts + Categories)
* Nested JSON responses (Post with Comments)
* Pagination & filtering
* Proper error handling
* Authentication & authorization

---

## 👤 Author

**Khairunnisya Lubis**
Learning Rust, Backend Engineering & Security

---

## 📜 License

This project is open‑source and available for learning purposes.
