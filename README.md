# User REST API 

This is a simple REST API built using Node.js and Express.

## Features
- Get user by ID
- Update user (PATCH)
- Delete user (DELETE)
- Add User (POST)

## Tech Stack
- Node.js
- Express.js

##  API Endpoints

### GET user
GET /api/users/:id

### UPDATE user
PATCH /api/users/:id

Body:
{
  "name": "New Name",
  "email": "new@email.com"
}

### DELETE user
DELETE /api/users/:id

## ▶️ How to run
1. Install dependencies:
npm install

2. Start server:
npm start

Server runs on:
http://localhost:8002

## 📌 Note
Currently uses in-memory array (no database).
