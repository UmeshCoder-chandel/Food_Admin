# Food Delivery Admin Panel

A full-stack admin panel for managing a food delivery system built with React.js, Node.js (Express), and MongoDB.

## Features

- Dashboard with total users, products, orders, and revenue statistics
- User Management (CRUD operations)
- Category Management (CRUD operations)
- Product Management (CRUD operations with category selection)
- Order Creation and Management
- MongoDB Aggregation for dashboard statistics

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (v4 or higher)
- npm or yarn

## Installation

1. Clone the repository:
\`\`\`bash
git clone <repository-url>
cd food-delivery-admin
\`\`\`

2. Install backend dependencies:
\`\`\`bash
cd backend
npm install
\`\`\`

3. Install frontend dependencies:
\`\`\`bash
cd ../frontend
npm install
\`\`\`

4. Create a .env file in the backend directory:
\`\`\`
MONGODB_URI=mongodb://localhost:27017/food-delivery-admin
PORT=5000
\`\`\`

## Running the Application

1. Start the backend server:
\`\`\`bash
cd backend
npm start
\`\`\`

2. Start the frontend development server:
\`\`\`bash
cd frontend
npm start
\`\`\`

The application will be available at http://localhost:3000

## API Endpoints

- Users:
  - GET /api/users - List all users
  - POST /api/users - Add user
  - PUT /api/users/:id - Update user
  - DELETE /api/users/:id - Delete user

- Categories:
  - GET /api/categories - List all categories
  - POST /api/categories - Add category
  - PUT /api/categories/:id - Update category
  - DELETE /api/categories/:id - Delete category

- Products:
  - GET /api/products - List all products
  - POST /api/products - Add product
  - PUT /api/products/:id - Update product
  - DELETE /api/products/:id - Delete product

- Orders:
  - POST /api/orders - Create new order
  - GET /api/orders - List all orders

- Dashboard:
  - GET /api/dashboard - Get dashboard statistics

## Technologies Used

- Frontend:
  - React.js
  - Material-UI
  - React Router
  - Axios

- Backend:
  - Node.js
  - Express.js
  - MongoDB
  - Mongoose

## Project Structure

\`\`\`
.
├── backend/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   └── server.js
└── frontend/
    ├── public/
    └── src/
        ├── components/
        ├── pages/
        ├── App.js
        └── index.js
\`\`\`