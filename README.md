# Quiz App – HTML & JavaScript

This project is a **simple frontend application** built using **HTML and JavaScript** that demonstrates how to send **GET** and **POST** requests to a backend API.

It is mainly used for learning and practice purposes.

---

## 🚀 Features

* User Signup using **POST request**
* Fetch data using **GET request**
* Simple and clean HTML UI
* Uses JavaScript `fetch()` API

---

## 🛠️ Technologies Used

* HTML5
* JavaScript (Vanilla JS)
* Fetch API
* Backend API (running on localhost)

---

## 📁 Project Structure

```
Project/
│── signup.html
│── login.html
│── script.js
│── README.md
```

---

## 🔗 API Endpoints Used

### ▶️ Signup (POST Request)

```http
POST http://localhost:8080/api/signup
```

**Request Body (JSON):**

```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "123456"
}
```

---

### ▶️ Example GET Request

```http
GET http://localhost:8080/api/users
```

**JavaScript Example:**

```javascript
fetch("http://localhost:8080/api/users")
  .then(res => res.json())
  .then(data => console.log(data));
```

---

## 🧪 How to Run

1. Clone the repository

```bash
git clone https://github.com/vikasrathore11/Qize_App.git
```

2. Open project folder

```bash
cd Qize_App
```

3. Open `signup.html` in browser

4. Make sure backend server is running on `localhost:8080`

---

## 📌 Notes

* This project only covers frontend logic
* Backend API should be created separately
* CORS should be enabled in backend if required

---

## 👨‍💻 Author

**Vikas Rathore**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub 🙂
