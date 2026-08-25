# CODESTER-ONLINE JUDGE
This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Table of Contents

  1. Overview
  2. Features
  3. Technologies Used
  4. Prerequisites                                              
  5. Installation
  6. Backend
  7. Compiler
  8. Frontend
  9. Environment Variables
  10. Local Development
  11. Docker Deployment




### OVERVIEW

This is a full-stack online judge platform built with the MERN stack (MongoDB, Express, React, Node.js). The platform allows users to solve coding problems, submit solutions, and view results. It includes features such as user authentication, problem management, code compilation, and execution in an isolated environment .

### Features
1. User authentication with JWT.
2. Problem management (creation, editing, and deletion).
3. Code compilation and execution using a custom compiler.
4. Leaderboard for tracking user performance.


### Technologies Used

#### Frontend: React, Axios

#### Backend: Node.js, Express, MongoDB, Mongoose

#### Compiler: Node.js, Docker

#### Authentication: JWT (JSON Web Token)

#### Deployment: Docker, AWS EC2, ECR ,Vercel

### Prerequisites
1. Node.js and npm installed on your machine
2. Docker and Docker Compose installed
3. MongoDB Atlas account

## Installation

### Backend
#### Clone the repository:

```git
git clone https://github.com/kavita9404/OJ.git
cd OJ/backend
```

#### Install dependencies:
```git
npm install
```

### Compiler
#### Setup compiler:

```git
cd OJ/compiler
```
#### Install dependencies:

```git
npm install
```

### Frontend
#### Setup frontend
```git
cd OJ/frontend
```
 #### Install dependencies:
 ```git
npm install
```

## Environment Variables
### Create a .env file in the root of each repository (backend and compiler) and add the following variables:

#### Backend
```
MONGO_URI=your_mongo_uri
JWT_SECRET=your_jwt_secret
```
#### Compiler
```
REACT_APP_BACKEND_URL=backend_url
REACT_APP_COMPILER_URL=compiler_url
```
## Running the Project
### Local Development
#### Backend
##### Start the backend server:

```git
nodemon index.js
```

#### Compiler
##### Start the compiler server (this contains all the routes for compiling and judging code)

```git
nodemon compiler.js
```

#### Frontend
##### Start the frontend server

```git
npm start
```

## Docker Compose 
### Create a docker compose file outside your backend,compiler and frontend folders

```javascript
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - backend_port:backend_port  //port mapping
    depends_on:
      - mongodb
    environment:
      - MONGO_URI=your_mongo_uri

  compiler:
build: ./compiler
    ports:
      - compiler_port:compiler_port  //port mapping
    depends_on:
      - mongodb
    environment:
      - MONGO_URI=your_mongo_uri
  mongodb:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:

```
## Docker Deployment
### Start all servers with a single docker compose command
```git
Docker-compose up -d
```


 


