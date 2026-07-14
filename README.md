# Checkpoint Project Partner and Project Selection

## Project Partner

I intend to complete this project individually. I will be responsible for planning, designing, developing, testing, and deploying the MERN application. I will consult the instructor whenever guidance is needed during the different project phases.

## Selected Project

**Project Title:** MERN Task Management Application

**Repository Name:** `mern-task-management-app`

## Project Description

The selected project is a full-stack task management web application developed using MongoDB, Express.js, React.js, and Node.js. The application will allow users to create accounts, log in securely, and manage their daily tasks.

Registered users will be able to create, view, update, and delete tasks. Each task will contain information such as its title, description, due date, priority, status, and assigned category. Users will also be able to mark tasks as completed and filter tasks according to their status or priority.

## Main Features

1. User registration and secure login.
2. User authentication using JSON Web Tokens.
3. Creation of new tasks.
4. Viewing all tasks belonging to a user.
5. Updating task information.
6. Deleting tasks.
7. Marking tasks as completed or pending.
8. Filtering tasks by status, priority, or category.
9. Responsive React user interface.
10. Deployment of the completed application online.

## MERN Technologies

* **MongoDB:** Stores users, tasks, categories, and application data.
* **Express.js:** Handles API routes and server-side requests.
* **React.js:** Creates the application’s interactive user interface.
* **Node.js:** Runs the back-end server.
* **Mongoose:** Creates schemas and communicates with MongoDB.
* **JSON Web Token:** Supports user authentication.
* **CSS:** Styles the interface and makes it responsive.

## Project Phases

### Phase 1: Front-End Development

The front end will be developed using React.js and CSS. It will include pages and components for registration, login, dashboard navigation, task creation, task editing, task filtering, and task display.

### Phase 2: Back-End Development

The back end will include MongoDB models, Express routes, controllers, middleware, authentication, and CRUD operations. The API will allow authenticated users to manage their tasks securely.

### Phase 3: Deployment

The application will be prepared for deployment by configuring environment variables, creating production settings, connecting the application to MongoDB Atlas, and hosting the front end and back end on suitable cloud platforms.

## Proposed Repository Structure

```text
mern-task-management-app/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── .gitignore
├── README.md
└── package.json
```

## Expected Outcome

At the end of the project, the application will provide a functional and user-friendly platform through which users can organize, monitor, and complete their tasks. The project will demonstrate front-end development, REST API creation, database integration, authentication, CRUD operations, testing, version control, and cloud deployment using the MERN stack.
