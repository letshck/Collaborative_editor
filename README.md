# Real-time Collaborative Editor

A real-time collaborative code editor built with React, Node.js, and Socket.IO. Multiple users can edit code simultaneously and see each other's changes in real-time.

## Features

- Real-time collaboration
- Monaco Editor (VS Code's editor)
- Syntax highlighting for JavaScript
- Dark theme
- Clean and responsive UI

## Setup Instructions

### Server

1. Navigate to the server directory:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   npm start
   ```

The server will run on http://localhost:5000

### Client

1. Navigate to the client directory:
   ```bash
   cd client
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

The client will run on http://localhost:3000

## How to Use

1. Open http://localhost:3000 in multiple browser windows
2. Start typing in any window
3. See the changes reflect in real-time across all connected windows

## Technologies Used

- React
- Node.js
- Socket.IO
- Monaco Editor
- Express