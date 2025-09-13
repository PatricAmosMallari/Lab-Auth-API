# Lab Authentication API

## Description
This lab project builds a simple authentication system with Express.js, MySQL, and JWT. It covers signup, login, logout, and a JWT-protected profile route. All APIs are tested using Postman.

## Author
Patric Mallari

## Tech Stack
- Express.js
- MySQL
- JWT
- Bcrypt
- Postman

## Features
- Signup: Hashes and stores passwords
- Login: Issues signed JWT
- Logout: Ends session (handled client-side)
- Profile: Accessible only with valid JWT

## Installation
1. Install required packages:
npm init -y
npm install express mysql2 jsonwebtoken bcrypt dotenv
2. Set up MySQL database.
3. Configure .env variables (DB, JWT).