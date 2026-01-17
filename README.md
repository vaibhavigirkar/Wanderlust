📚 Classroom Listing & Review Web Application

WanderLust is a web-based hotel booking platform that allows users to browse, compare, and reserve accommodations online.

A full-stack web application built using the MERN-stack backend ecosystem (Node.js, Express, MongoDB) with EJS for server-side rendering.
The platform allows users to register, authenticate, create listings/posts, and add reviews, following an MVC-based architecture.

🚀 Features

🔐 User Authentication (Register / Login)

🏷️ Create, Read, Update, Delete (CRUD) Listings

⭐ Add and manage reviews for listings

🧩 MVC-based project structure

🖥️ Server-side rendering using EJS templates

🗄️ MongoDB database with Mongoose schemas

⚙️ Middleware support for validation & authorization

🛠️ Tech Stack

Frontend

EJS (Embedded JavaScript Templates)

HTML, CSS

Backend

Node.js

Express.js

Database

MongoDB

Mongoose ODM

Other Tools

Middleware for authentication & validation

RESTful routing

MVC Architecture

📂 Project Structure
Major_Project1/
│
├── models/
│   ├── user.js
│   ├── listing.js
│   └── review.js
│
├── routes/
│   ├── user.js
│   └── post.js
│
├── views/
│   └── classroom/
│       └── page.ejs
│
├── init/
│   ├── data.js
│   └── index.js
│
├── middleware.js
├── app.js
├── server.js
├── package.json
└── README.md

⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

2️⃣ Install Dependencies
npm install

3️⃣ Setup Environment Variables

Create a .env file and add:

MONGO_URI=your_mongodb_connection_string
PORT=3000

4️⃣ Initialize Database (Optional)
node init/index.js

5️⃣ Run the Application
node server.js


or (for development)

nodemon server.js


Visit 👉 http://localhost:3000

🧠 Architecture Overview

Models – Define MongoDB schemas (User, Listing, Review)

Routes – Handle application routing and business logic

Views – Render UI using EJS templates

Middleware – Authentication, authorization, validation

Server – Express server handling requests & responses

🎯 Use Cases

Classroom or educational listing systems

Review-based platforms

Learning MVC & backend development

Final-year engineering project

📌 Future Enhancements

Role-based access control (Admin/User)

Image uploads using Cloudinary

Pagination & search functionality

Client-side validation

UI enhancement with Tailwind / Bootstrap

👩‍💻 Author

Vaibhavi Girkar
Final Year Engineering Student (CSE – AIML)
Frontend & Full-Stack Web Developer

📧 Email: vaibhavigirkar@gmail.com

🌐 GitHub: https://github.com/vaibhavigirkar

⭐ Support

If you like this project, don’t forget to star ⭐ the repository!
