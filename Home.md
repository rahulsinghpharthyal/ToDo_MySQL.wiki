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
    git clone https://github.com/your-username/todo-app.git
    ```

2. Navigate to the project folder:
    ```bash
    cd todo-app
    ```

3. Install the required dependencies:
    ```bash
    npm install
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
    npm start
    ```

The server should be running at `http://localhost:8000`.

---

## API Endpoints

### 1. Create Todo
- **URL**: `/create-todo`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "title": "My new task",
    "description": "Description of the task",
    "status": "Pending" // Optional, default is "Pending"
  }

