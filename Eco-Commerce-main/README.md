# MERN E-Commerce Application

A full-stack E-Commerce Web Application built using MongoDB, Express.js, React.js, and Node.js. The platform provides a seamless shopping experience for customers and a powerful admin dashboard for managing products and orders.

## Features

### Customer Features
- User Registration & Login
- Product Browsing
- Product Search & Filtering
- Shopping Cart Management
- Order Placement
- Order Tracking

### Admin Features
- Admin Authentication
- Add New Products
- Update/Delete Products
- Manage Orders
- Inventory Management

## Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS

### Backend
- Node.js
- Express.js

### Database
- MongoDB

## Project Structure

```
Eco-Commerce-main
│
├── src/                    # Frontend
├── forever-full-stack
│   ├── admin/              # Admin Panel
│   └── backend/            # Backend API
│
├── public/
└── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/sghprince/mern-ecommerce-app.git
cd mern-ecommerce-app
```

### Install Frontend Dependencies

```bash
npm install
```

### Install Admin Dependencies

```bash
cd forever-full-stack/admin
npm install
```

### Install Backend Dependencies

```bash
cd ../backend
npm install
```

## Environment Variables

Create a `.env` file inside the backend folder and add:

```env
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_SECRET_KEY=your_secret
```

## Run Project

### Frontend

```bash
npm run dev
```

### Admin Panel

```bash
cd forever-full-stack/admin
npm run dev
```

### Backend

```bash
cd forever-full-stack/backend
npm start
```


## Author

Prince Singh
