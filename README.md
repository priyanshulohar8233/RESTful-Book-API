# RESTful Book API

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MIT License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)

A simple Node.js Express application demonstrating fundamental REST API principles through CRUD (Create, Read, Update, Delete) operations on an in-memory list of books. This project serves as an excellent starting point for understanding basic API development, Express routing, HTTP methods, and handling JSON data, all without the complexity of a persistent database.

## Table of Contents

*   [Features](#features)
*   [Technologies Used](#technologies-used)
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Running the Server](#running-the-server)
*   [API Endpoints](#api-endpoints)
    *   [Books](#books)
*   [Testing the API](#testing-the-api)
*   [Project Structure](#project-structure)
*   [Contributing](#contributing)
*   [License](#license)
*   [Contact](#contact)

## Features

*   **Create (POST):** Add new books with a title and author.
*   **Read (GET):** Retrieve a list of all books or a single book by its ID.
*   **Update (PUT):** Modify the title and/or author of an existing book.
*   **Delete (DELETE):** Remove a book by its ID.
*   **In-Memory Storage:** No database required; data is stored in a simple JavaScript array.
*   **JSON Handling:** All requests and responses use JSON format.

## Technologies Used

*   **Node.js:** JavaScript runtime environment.
*   **Express.js:** Fast, unopinionated, minimalist web framework for Node.js.
*   **npm:** Node package manager for managing project dependencies.

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

Before you begin, ensure you have the following installed:

*   **Node.js & npm:**
    *   Download and install from [nodejs.org](https://nodejs.org/).
    *   Verify installation:
        ```bash
        node -v
        npm -v
        ```
*   **Git (Optional, for cloning):**
    *   Download and install from [git-scm.com](https://git-scm.com/).
*   **API Client (Optional, for testing):**
    *   [Postman](https://www.postman.com/downloads/)
    *   [Insomnia](https://insomnia.rest/download)
    *   [Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client) (VS Code extension)

### Installation

1.  **Clone the repository (if you haven't already):**
    ```bash
    git clone https://github.com/YOUR_USERNAME/RESTful-Book-API.git
    cd RESTful-Book-API
    ```
    *(Replace `YOUR_USERNAME` with your GitHub username and `RESTful-Book-API` with your actual repository name if different.)*

2.  **Install project dependencies:**
    ```bash
    npm install
    ```

### Running the Server

1.  Start the Node.js server:
    ```bash
    node app.js
    ```
    or, if you have `nodemon` installed (highly recommended for development for auto-restarts):
    ```bash
    nodemon app.js
    ```
    You should see the message: `Server is running on http://localhost:3000`

The API will be accessible at `http://localhost:3000`.

## API Endpoints

All endpoints are prefixed with `http://localhost:3000`.

### Books

| Method | Endpoint      | Description                               | Request Body (JSON)                       | Response (JSON)                                       | Status Codes                                 |
| :----- | :------------ | :---------------------------------------- | :---------------------------------------- | :---------------------------------------------------- | :------------------------------------------- |
| `GET`  | `/books`      | Retrieves all books.                      | `N/A`                                     | `[{id, title, author}, ...]`                          | `200 OK`                                     |
| `GET`  | `/books/:id`  | Retrieves a single book by ID.            | `N/A`                                     | `{id, title, author}`                                 | `200 OK`, `404 Not Found`                    |
| `POST` | `/books`      | Adds a new book.                          | `{"title": "...", "author": "..."}`       | `{id, title, author}` (of the new book)               | `201 Created`, `400 Bad Request`             |
| `PUT`  | `/books/:id`  | Updates an existing book by ID.           | `{"title": "...", "author": "..."}`       | `{id, title, author}` (of the updated book)           | `200 OK`, `404 Not Found`                    |
| `DELETE`|`/books/:id`  | Deletes a book by ID.                     | `N/A`                                     | `N/A` (No Content)                                    | `204 No Content`, `404 Not Found`            |

## Testing the API

You can use a tool like Postman, Insomnia, or Thunder Client (VS Code Extension) to test the endpoints.

**Example cURL Commands:**

*   **Get all books:**
    ```bash
    curl -X GET http://localhost:3000/books
    ```

*   **Add a new book:**
    ```bash
    curl -X POST -H "Content-Type: application/json" -d '{"title": "The Great Gatsby", "author": "F. Scott Fitzgerald"}' http://localhost:3000/books
    ```

*   **Get a specific book (e.g., ID '1'):**
    ```bash
    curl -X GET http://localhost:3000/books/1
    ```

*   **Update a book (e.g., ID '1'):**
    ```bash
    curl -X PUT -H "Content-Type: application/json" -d '{"title": "The Great Gatsby (Revised)"}' http://localhost:3000/books/1
    ```

*   **Delete a book (e.g., ID '1'):**
    ```bash
    curl -X DELETE http://localhost:3000/books/1
    ```

## Project Structure
