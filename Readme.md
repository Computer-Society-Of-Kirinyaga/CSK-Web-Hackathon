**Web Development Track**

---

# 🌐 CSK Hackathon — Web Development Track  

## Overview  
The CSK Web Hackathon is a progressive challenge designed to take participants from **basic web concepts** to **real-world fullstack applications**.  
From **March 16 to March 27**, participants will build projects of increasing complexity, guided by daily challenges and milestones.  

Structure:  
**Learn → Build → Deploy → Showcase**  

---

## 🛠️ Technologies
- **Frontend:** Html, CSS, React, Javascript, TypeScript, Tailwind CSS  
- **Backend:** .NET/C#, Node.js, Express,Nest.js, MongoDB/PostgreSQL/mySQL 
- **Fullstack:** MERN Stack,PERN stack, Next.js, Supabase/Firebase  
- GitHub for collaboration  
- Deployment: Vercel / Render / Netlify  

---

## 📅 Hackathon Timeline  

| Day | Focus | Project |
|-----|-------|---------|
| Day 1 | Setup & First Web App | Mini Frontend Starter |
| Day 2 | Styling with Tailwind | Mini Frontend Starter |
| Day 3 | Components & Props | Mini Frontend Starter |
| Day 4 | Routing & Navigation | Major Frontend Project |
| Day 5 | Forms & Validation | Major Frontend Project |
| Day 6 | Backend Setup | Beginner Backend Project |
| Day 7 | REST APIs & Database | Beginner Backend Project |
| Day 8 | Authentication & Security | Intermediate Backend Project |
| Day 9 | State Management & API Integration | Intermediate Backend Project |
| Day 10 | 🏆 Final Project | Major Fullstack Project |

---

## 🧑‍💻 Project Breakdown  

### **Frontend Projects**  
# 🌱 Mini Frontend Project (Beginner)  
  *Personal Portfolio Website*  
  - Responsive layout with Tailwind CSS  
  - Sections: About, Projects, Contact  
  - Simple animations

  --- 


**Project:** Personal Portfolio Website  

## 🎯 Goal  
Build a simple, responsive personal portfolio website using **React + Tailwind CSS**. This project introduces beginners to layouts, styling, and reusable components while keeping things approachable.

---

## 🛠️ Requirements  

### Core Features  
- **Responsive Layout**  
  - Works on mobile, tablet, and desktop.  
  - Use Tailwind’s grid and flex utilities.  

- **Sections**  
  1. **About Me**: Short introduction, photo, and background.  
  2. **Projects**: Cards showcasing 2–3 sample projects with titles, descriptions, and links.  
  3. **Contact**: Simple form (name, email, message) or clickable social links.  

- **Simple Animations**  
  - Hover effects on buttons and project cards.  
  - Fade-in or slide-in animations using Tailwind transitions or a lightweight library like Framer Motion.  

---

## 📅 Suggested Timeline (Hackathon Days 1–3)  

| Day | Focus | Task |
|-----|-------|------|
| Day 1 | Setup | Create React app, install Tailwind, set up folder structure |
| Day 2 | Layout & Styling | Build responsive header, About section, and footer |
| Day 3 | Components & Props | Add reusable ProjectCard component, Contact form, and animations |

---

## 🧩 Step-by-Step Guide  

### Day 1: Setup  
- Initialize project with `create-react-app` or Vite.  
- Install Tailwind CSS and configure it.  
- Create basic file structure:  
  ```
  src/
    components/
    pages/
    App.tsx
  ```

### Day 2: Layout & Styling  
- Build a **Navbar** with links to About, Projects, Contact.  
- Create an **About section** with a profile image and short bio.  
- Add a **Footer** with copyright or social links.  
- Use Tailwind classes like `flex`, `grid`, `p-4`, `text-center`.  

### Day 3: Components & Props  
- Create a **ProjectCard component**:  
  ```tsx
  function ProjectCard({ title, description, link }) {
    return (
      <div className="p-4 border rounded shadow hover:scale-105 transition">
        <h3 className="text-xl font-bold">{title}</h3>
        <p>{description}</p>
        <a href={link} className="text-blue-500">View Project</a>
      </div>
    );
  }
  ```
- Render multiple cards in the Projects section.  
- Add **Contact form** with inputs styled using Tailwind.  
- Add hover animations and transitions for interactivity.  

---

## 📌 Submission Guidelines  
- Push code to GitHub.  
- Ensure the site runs without errors.  
- Include a short description in your PR.  
- Optional: Deploy on Netlify or Vercel and share the live link.  

---

## ✅ Learning Outcomes  
By completing this mini project, participants will:  
- Understand how to set up a React + Tailwind project.  
- Learn responsive design basics.  
- Practice creating reusable components.  
- Add simple animations for interactivity.  
- Build confidence with a complete beginner-friendly web app.  

---

# 🚀 Major Frontend Project (Intermediate)  
  *Task Manager Web App*  
  - React components for tasks  
  - Routing & navigation  
  - Local storage persistence  
  - Filtering and sorting  

 

---

**Project:** Task Manager Web App  

## 🎯 Goal  
Build a **task management application** using **React + Tailwind CSS**, introducing routing, navigation, local storage persistence, and task filtering/sorting. This project helps participants move beyond static sites into interactive, state-driven applications.

---

## 🛠️ Requirements  

### Core Features  
- **React Components for Tasks**  
  - TaskCard component for individual tasks  
  - TaskList component to render multiple tasks  
  - AddTaskForm component for creating new tasks  

- **Routing & Navigation**  
  - Use React Router for multiple pages:  
    - `/` → Dashboard (list of tasks)  
    - `/add` → Add new task form  
    - `/completed` → Completed tasks  

- **Local Storage Persistence**  
  - Save tasks in `localStorage` so they remain after refresh  
  - Load tasks from storage on app start  

- **Filtering & Sorting**  
  - Filter tasks by status (completed, pending)  
  - Sort tasks by date or priority  

---

## 📅 Suggested Timeline (Hackathon Days 4–5)  

| Day | Focus | Task |
|-----|-------|------|
| Day 4 | Routing & Navigation | Set up React Router, create pages |
| Day 5 | Forms, State & Persistence | Build task form, save tasks to localStorage, add filtering/sorting |

---

## 🧩 Step-by-Step Guide  

### Day 4: Routing & Navigation  
- Install React Router (`npm install react-router-dom`).  
- Create routes:  
  ```tsx
  <BrowserRouter>
    <Routes>
      <Route path="/" element={<Dashboard />} />
      <Route path="/add" element={<AddTask />} />
      <Route path="/completed" element={<CompletedTasks />} />
    </Routes>
  </BrowserRouter>
  ```
- Add a **Navbar** with links to each route.  

### Day 5: Forms, State & Persistence  
- Create **AddTaskForm** with inputs: title, description, due date, priority.  
- Use `useState` to manage tasks.  
- Save tasks to `localStorage`:  
  ```tsx
  useEffect(() => {
    localStorage.setItem("tasks", JSON.stringify(tasks));
  }, [tasks]);
  ```
- Load tasks on app start:  
  ```tsx
  useEffect(() => {
    const saved = localStorage.getItem("tasks");
    if (saved) setTasks(JSON.parse(saved));
  }, []);
  ```
- Implement **filtering** (show only completed/pending).  
- Implement **sorting** (by due date or priority).  

---

## 📌 Submission Guidelines  
- Push code to GitHub.  
- Ensure the app runs without errors.  
- Include screenshots or a short demo video.  
- Optional: Deploy on Netlify/Vercel and share the live link.  

---

## ✅ Learning Outcomes  
By completing this project, participants will:  
- Understand routing with React Router.  
- Build reusable components for tasks.  
- Manage state with React hooks.  
- Persist data using localStorage.  
- Implement filtering and sorting logic.  
- Gain confidence building interactive web apps.  


---

# **Backend Projects**  

# ⚙️ Beginner Backend Project 
 
  *Notes REST API*  
  - Node.js + Express  
  - CRUD operations with MongoDB/PostgreSQL  
  - Basic error handling  

participants are allowed to use  different stacks they prefer (Node.js/Express, .NET/C#, Python Django/Flask/FastAPI, or NestJS).  

---

**Project:** Notes REST API  

## 🎯 Goal  
Build a simple **REST API** for managing notes. This project introduces backend fundamentals: setting up a server, handling routes, connecting to a database, and implementing CRUD operations.  

---

## 🛠️ Requirements  

### Core Features  
- **CRUD Operations**  
  - Create a new note  
  - Read all notes or a single note  
  - Update a note  
  - Delete a note  

- **Database Integration**  
  - Use MongoDB or PostgreSQL (participants can choose)  
  - Store notes with fields: `id`, `title`, `content`, `createdAt`  

- **Basic Error Handling**  
  - Return proper status codes (200, 201, 400, 404, 500)  
  - Handle invalid requests gracefully  

---

## 📅 Suggested Timeline (Hackathon Days 6–7)  

| Day | Focus | Task |
|-----|-------|------|
| Day 6 | Backend Setup | Initialize project, set up server, connect to DB |
| Day 7 | CRUD Operations | Implement routes for notes, add error handling |

---

## 🧩 Step-by-Step Guide  

### Day 6: Backend Setup  
- **Option 1: Node.js + Express**  
  ```js
  const express = require("express");
  const app = express();
  app.use(express.json());

  app.listen(3000, () => console.log("Server running on port 3000"));
  ```
- Connect to MongoDB (via Mongoose) or PostgreSQL.  

- **Option 2: .NET / C# (ASP.NET Core)**  
  - Create a Web API project with `dotnet new webapi`.  
  - Add a `NotesController` with endpoints.  

- **Option 3: Python (Flask/FastAPI/Django)**  
  - Flask: `pip install flask` → create routes with `@app.route`.  
  - FastAPI: `pip install fastapi uvicorn` → define endpoints with decorators.  
  - Django: use Django REST Framework for API endpoints.  

- **Option 4: NestJS**  
  - `nest new notes-api` → generate a Notes module.  
  - Use decorators like `@Get()`, `@Post()` for routes.  

---

### Day 7: CRUD Operations  

- **Create Note (POST /notes)**  
  - Accept JSON body `{ "title": "My Note", "content": "Details..." }`  
  - Save to database, return `201 Created`.  

- **Read Notes (GET /notes)**  
  - Return all notes as JSON.  
  - Support `GET /notes/:id` for a single note.  

- **Update Note (PUT /notes/:id)**  
  - Modify title/content.  
  - Return updated note.  

- **Delete Note (DELETE /notes/:id)**  
  - Remove note from database.  
  - Return `204 No Content`.  

- **Error Handling**  
  - If note not found → return `404 Not Found`.  
  - If invalid input → return `400 Bad Request`.  
  - Catch server errors → return `500 Internal Server Error`.  

---

## 📌 Submission Guidelines  
- Push code to GitHub.  
- Include instructions in README for running the API.  
- Ensure endpoints work with Postman or curl.  
- Optional: Deploy on Render, Railway, or Azure.  

---

## ✅ Learning Outcomes  
By completing this project, participants will:  
- Understand how to set up a backend server.  
- Learn REST API fundamentals.  
- Practice CRUD operations with a database.  
- Handle errors and return proper HTTP status codes.  
- Gain confidence building backend services.  

---

# 🔐 Intermediate Backend Project  

  *Event Management API*  
  - Endpoints for events, users, and registrations  
  - JWT authentication & secure routes  
  - Validation and error handling  

---

**Project:** Event Management API  

## 🎯 Goal  
Build a backend API that manages **events, users, and registrations**. This project introduces authentication with JWT, secure routes, and robust validation/error handling.  

---

## 🛠️ Requirements  

### Core Features  
- **Endpoints**  
  - `POST /users/register` → Create a new user  
  - `POST /users/login` → Authenticate user, return JWT  
  - `GET /events` → List all events  
  - `POST /events` → Create new event (secure route)  
  - `PUT /events/:id` → Update event (secure route)  
  - `DELETE /events/:id` → Delete event (secure route)  
  - `POST /events/:id/register` → Register user for event  

- **JWT Authentication & Secure Routes**  
  - Protect event creation, update, and deletion routes  
  - Only authenticated users can register for events  

- **Validation & Error Handling**  
  - Validate user input (e.g., email format, password length, event date)  
  - Return proper status codes (400 for bad input, 401 for unauthorized, 404 for not found)  
  - Handle server errors gracefully  

---

## 📅 Suggested Timeline (Hackathon Days 8–9)  

| Day | Focus | Task |
|-----|-------|------|
| Day 8 | Authentication & Secure Routes | Implement user registration/login, JWT auth |
| Day 9 | Validation & Error Handling | Add input validation, error handling, finalize endpoints |

---

## 🧩 Step-by-Step Guide  

### Day 8: Authentication & Secure Routes  
- **User Registration**  
  - Accept JSON body `{ "name": "Jeff", "email": "jeff@example.com", "password": "secret123" }`  
  - Hash password before saving (e.g., bcrypt).  

- **User Login**  
  - Verify email/password.  
  - Return JWT token signed with secret key.  

- **Secure Routes**  
  - Middleware to check JWT in `Authorization` header.  
  - Example (Node.js + Express):  
    ```js
    const jwt = require("jsonwebtoken");

    function authMiddleware(req, res, next) {
      const token = req.headers["authorization"];
      if (!token) return res.status(401).json({ error: "Unauthorized" });

      try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
      } catch {
        res.status(401).json({ error: "Invalid token" });
      }
    }
    ```

### Day 9: Validation & Error Handling  
- **Validation**  
  - User: email must be valid, password ≥ 6 chars.  
  - Event: title required, date must be in the future.  
  - Registration: prevent duplicate registrations.  

- **Error Handling**  
  - Use centralized error handler middleware.  
  - Return consistent JSON error responses.  

---

## 📌 Submission Guidelines  
- Push code to GitHub.  
- Include README with setup instructions.  
- Test endpoints with Postman or curl.  
- Optional: Deploy on Render, Railway, or Azure.  

---

## ✅ Learning Outcomes  
By completing this project, participants will:  
- Understand JWT authentication and secure routes.  
- Implement user registration and login flows.  
- Validate input data and handle errors properly.  
- Build a multi-entity API (users, events, registrations).  
- Prepare for fullstack integration in the final project.  




---
Alright, let’s fully expand the **Major Fullstack Project (Real-World): Community Hub Platform** with details, keeping it flexible so participants can choose their preferred language or framework (JavaScript/TypeScript, Python, C#, etc.). This is the capstone project that ties everything together.  

---

# 🌍 Major Fullstack Project (Real-World)  
**Project:** Community Hub Platform  

## 🎯 Goal  
Build a **community hub application** where users can register, log in, create posts, and interact with others. This project combines frontend, backend, authentication, and deployment — simulating a real-world fullstack app.  

---

## 🛠️ Requirements  

### Core Features  
- **Authentication**  
  - User registration and login  
  - JWT or provider-based auth (Supabase, Firebase, Auth0)  
  - Secure routes for creating posts  

- **Database Integration**  
  - Store users and posts in a database (MongoDB, PostgreSQL, MySQL, or Firebase/Supabase)  
  - Post fields: `id`, `title`, `content`, `author`, `createdAt`  

- **Frontend (React/Next.js or alternative)**  
  - Responsive UI with Tailwind CSS (or Bootstrap/Material UI if preferred)  
  - Multiple pages/screens: Home, Login/Register, Dashboard, Post Details  
  - Navigation and routing  

- **Backend (choice of stack)**  
  - **JavaScript/TypeScript**: Node.js + Express or NestJS  
  - **Python**: Django REST Framework or FastAPI  
  - **C#**: ASP.NET Core Web API  
  - CRUD endpoints for posts and users  
  - Middleware for authentication and validation  

- **CRUD Operations for Posts**  
  - Create new post (secure route)  
  - Read all posts or single post  
  - Update post (only by author)  
  - Delete post (only by author)  

- **Deployment**  
  - Frontend: Vercel, Netlify  
  - Backend: Render, Railway, Azure, or Heroku  
  - Database: Supabase, Firebase, MongoDB Atlas, or hosted PostgreSQL  

---

## 📅 Suggested Timeline (Hackathon Day 10)  

| Step | Focus | Task |
|------|-------|------|
| Morning | Setup | Initialize frontend + backend projects, connect DB |
| Midday | Authentication | Implement user registration/login |
| Afternoon | CRUD Operations | Build post endpoints + frontend integration |
| Evening | Deployment | Deploy frontend + backend, share live link |

---

## 🧩 Step-by-Step Guide  

### 1. Setup  
- Create frontend project (Next.js or React).  
- Create backend project (Express, Django, ASP.NET, etc.).  
- Connect backend to database.  

### 2. Authentication  
- Implement user registration/login.  
- Store JWT in localStorage or use Firebase/Supabase auth.  
- Protect routes (e.g., only logged-in users can create posts).  

### 3. CRUD Operations  
- Backend: Implement `/posts` endpoints.  
- Frontend: Create forms for adding/editing posts.  
- Display posts in a list with links to details.  

### 4. Responsive UI  
- Use Tailwind CSS for layout and styling.  
- Ensure mobile-first design.  
- Add simple animations for interactivity.  

### 5. Deployment  
- Deploy frontend on Vercel/Netlify.  
- Deploy backend on Render/Railway/Azure.  
- Share live link with hackathon community.  

---

## 📌 Participation Workflow  
- Fork this repository.  
- Clone locally.  
- Complete daily challenges.  
- Push solutions to your fork.  
- Submit Pull Requests or issues using the Challenge Complete template.  

---

## 🎯 Final Project Guidelines  
The final fullstack project should include:  
- Multiple pages/screens  
- Navigation and routing  
- Reusable components  
- API integration (backend or external)  
- Authentication  
- Clean and readable styling  
- Deployment link  

---

## ✅ Learning Outcomes  
By completing this project, participants will:  
- Build responsive web interfaces  
- Create reusable components  
- Set up backend APIs with authentication  
- Integrate frontend and backend into a fullstack app  
- Deploy and present a complete real-world web application  

---

👉 This **Major Fullstack Project** is the culmination of the hackathon:  
- Start small with a **mini frontend project (portfolio)**  
- Level up with a **major frontend project (task manager)**  
- Learn backend basics with **notes API**  
- Tackle intermediate backend with **event management API**  
- Finish strong with a **community hub platform** that feels like a real-world app  

---