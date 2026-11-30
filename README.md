# 💼 InternMatch – Internship Matching Platform

InternMatch is a full-stack web application built using the MERN stack that helps students discover relevant internship opportunities based on their skills and interests.

The platform connects students with recruiters by providing separate functionalities for both user roles. Students can browse, filter, and apply for internships, while recruiters can create and manage internship listings and view applications.

Live Demo: [internmatch-silk.vercel.app](https://internmatch-silk.vercel.app/internships)

## ✨ Features

### 👨‍🎓 Student Features
- User registration and login.
- Browse available internship opportunities.
- Find relevant internships based on skills.
- Filter internship listings.
- Apply for available internships.

### 🏢 Recruiter Features
- Secure recruiter registration and login.
- Create and publish internship listings.
- Manage existing internship opportunities.
- View applications submitted by students.

### 🔐 Authentication & Security
- JWT-based authentication.
- Secure login and registration.
- Separate access for student and recruiter accounts.
- Role-based access control.

### 🎯 Skill-Based Matching
- Match students with relevant internship opportunities based on their skills.
- Help students discover suitable opportunities more efficiently.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| MongoDB | Database |
| Express.js | Backend framework |
| React.js | Frontend library |
| Node.js | Backend runtime |
| JWT | Authentication |
| JavaScript | Programming language |
| HTML5 & CSS3 | Structure and styling |
| Git & GitHub | Version control |

## 📂 Project Structure

The project follows a MERN stack architecture:

```text
InternMatch/
│
├── client/              # React frontend
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/              # Node.js and Express backend
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── package.json
│
└── README.md
```

*Note: Adjust this structure to match your actual repository.*

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd InternMatch
```

### 3. Install Backend Dependencies

```bash
cd server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the server directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Use the exact environment variable names configured in your backend code.

### 5. Start the Backend

```bash
npm start
```

### 6. Install Frontend Dependencies

Open another terminal:

```bash
cd client
npm install
```

### 7. Start the Frontend

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

*The commands may need adjustment depending on your package.json scripts.*

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Developing full-stack applications using the MERN stack.
- Building interactive user interfaces with React.js.
- Developing backend APIs using Node.js and Express.js.
- Integrating MongoDB for database management.
- Implementing JWT-based authentication.
- Managing different user roles and permissions.
- Developing skill-based matching functionality.
- Understanding frontend and backend integration.

## 🚀 Future Improvements

- Add student profile management.
- Implement internship application status tracking.
- Add email notifications for application updates.
- Improve internship recommendation algorithms.
- Add an advanced search and filtering system.

## 👨‍💻 Author

**Aditya Mahajan**

B.Tech – Computer Science and Engineering

- GitHub: [Your GitHub Profile](https://github.com/aditya56-ctrl)
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/in/aditya-mahajan-73a257302/)

---

⭐ If you find this project useful, consider giving it a star!
