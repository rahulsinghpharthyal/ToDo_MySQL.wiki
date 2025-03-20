Welcome to the ToDo_MySQL wiki!
# Todo App - API Documentation

This is a simple Todo app that implements basic CRUD operations using Express.js and MySQL. This app allows users to create, read, update, and delete tasks in a Todo list.

## Table of Contents

- [Installation](#installation)
- [API Endpoints](#api-endpoints)
  - [Create Todo](#create-todo)
  - [Get All Todos](#get-all-todos)
  - [Update Todo](#update-todo)
  - [Delete Todo](#delete-todo)
- [Error Handling](#error-handling)

---

## Installation

Follow these steps to set up the project locally:

1. Clone the repository:
    ```bash
    git clone https://github.com/rahulsinghpharthyal/ToDo_MySQL.git
    ```

2. Navigate to the project folder:
    ```bash
    cd todo-app
    ```

3. Install the required dependencies:
    ```bash
    npm install or yarn add
    ```

4. Set up your `.env` file to include database configuration:
    ```env
    DB_HOST=localhost
    DB_USER=root
    DB_PASSWORD=your_password
    DB_NAME=todo_app
    ```

5. Start the server:
    ```bash
    npm start or yarn run dev 
    ```

The server should be running at `http://localhost:8000` in local.
The server should be running at hosted URL `https://todo-mysql-f5m6.onrender.com` in render.

---

## API Endpoints

### 1. Create Todo
- **URL**: `/api/v1/todos/create-todo`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "title": "My new task",
    "description": "Description of the task",
    "status": "Pending" // Optional, default is "Pending"
  }

### 2. Get Todos
- **URL**: `/api/v1/todos/all-todos`
- **Method**: `GET`

### 3. Update Todo
- **URL**: `/api/v1/todos/update-todo/:id`
- **Method**: `PUT`
- **Request Body**:
  ```json
  {
    "title": "My new updated task",
    "description": "Description of the updated task",
    "status": "Completed"
  }
- **Request params**:
{id: 3}

### 4. Delete Todo
- **URL**: `/api/v1/todos/delete-todo/:id`
- **Method**: `DELETE`
- **Request params**:
{id: 3}