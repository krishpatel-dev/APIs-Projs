# 🌐 API & Web Development Projects

[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)](https://axios-http.com/)
[![EJS](https://img.shields.io/badge/EJS-A91E50?style=for-the-badge&logo=ejs&logoColor=white)](https://ejs.co/)

A collection of projects exploring fundamental web development concepts including JSON handling, HTTP requests, API authentication, REST APIs, and secrets management.

## 📋 Table of Contents
- [Projects Overview](#-projects-overview)
  - [JSON Handling](#-json-handling)
  - [Axios HTTP Client](#-axios-http-client)
  - [API Authentication](#-api-authentication)
  - [REST APIs](#-rest-apis)
  - [Secrets Project](#-secrets-project)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#-project-structure)
- [Key Learning Points](#-key-learning-points)

## 🚀 Projects Overview

### 📦 JSON Handling
Introduction to JSON data manipulation in Node.js, demonstrating parsing, stringifying, and working with complex nested data structures.

### 🌐 Axios HTTP Client
Exploration of HTTP requests using Axios, including GET requests with query parameters and error handling.

### 🔐 API Authentication
Understanding different authentication methods including Basic Auth, API Keys, and Bearer Tokens.

### 🔄 REST APIs
Building and consuming RESTful APIs with proper HTTP methods and status codes.

### 🛡️ Secrets Project
Best practices for managing sensitive information and environment variables in web applications.

## 🛠 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code, Sublime Text, etc.)

### Installation
1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   ```

2. **Install Dependencies**
   ```bash
   # For each project folder, run:
   cd "1 JSON"
   npm install
   cd ../"2 Axios"
   npm install
   # ... and so on for other projects
   ```

3. **Run Projects**
   ```bash
   # Navigate to any project folder
   cd "1 JSON"
   node index.js
   ```

4. **Access in Browser**
   Open `http://localhost:3000` in your web browser

## 📁 Project Structure

```
Section 28/
├── 1 JSON/                      # JSON data manipulation
│   ├── public/
│   │   └── styles/
│   ├── views/
│   │   └── index.ejs
│   ├── index.js
│   ├── package.json
│   └── recipe.json
│
├── 2 Axios/                     # HTTP client with Axios
│   ├── public/
│   │   └── styles/
│   ├── views/
│   │   └── index.ejs
│   ├── index.js
│   └── package.json
│
├── 3 API Authentication/        # Authentication methods
│   ├── views/
│   │   └── index.ejs
│   ├── index.js
│   └── package.json
│
├── 4 REST APIs/                 # REST API development
│   ├── views/
│   │   └── index.ejs
│   ├── index.js
│   └── package.json
│
└── 5 Secrets Project/           # Environment variables
    ├── public/
    │   ├── images/
    │   └── styles/
    ├── views/
    │   └── index.ejs
    ├── index.js
    └── package.json
```

## 🎯 Key Learning Points

### Core Web Development Concepts
- **Express.js**: Building web servers and RESTful APIs
- **JSON**: Data serialization and API communication
- **HTTP Methods**: GET, POST, PUT, DELETE operations
- **Authentication**: Basic Auth, API Keys, Bearer Tokens
- **Environment Variables**: Securing sensitive data

### Development Skills
- Node.js and ES6 modules
- Template engines (EJS)
- Middleware and routing
- Error handling and debugging
- API integration and consumption
- Security best practices

### External APIs Used
- **Bored API**: Random activity suggestions
- **Secrets API**: Authentication practice
- Custom JSON data structures

## 💻 How to Use

1. **For Learning**:
   - Start with "1 JSON" to understand data handling
   - Progress through each project sequentially
   - Examine the code and comments for explanations
   - Modify and experiment with different approaches

2. **API Keys Setup**:
   - For "3 API Authentication" and "4 REST APIs":
   - Create a `.env` file in the project root
   - Add your API credentials:
     ```
     API_USERNAME=your_username
     API_PASSWORD=your_password
     API_KEY=your_api_key
     BEARER_TOKEN=your_bearer_token
     ```

3. **Testing**:
   - Use browser developer tools to inspect network requests
   - Test different API endpoints and parameters
   - Verify authentication methods work correctly

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>