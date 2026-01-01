# ProShop eCommerce Platform

> Full-featured eCommerce platform built with MERN stack & Redux Toolkit

<img src="./frontend/public/images/screens.png">

A modern eCommerce application with complete shopping cart functionality, user authentication, admin panel, and PayPal integration.

## 🚀 Features

- **Shopping Cart** - Add/remove products, quantity management
- **User Authentication** - JWT-based login/register system
- **Product Management** - Browse, search, filter products
- **Reviews & Ratings** - User product reviews
- **Admin Panel** - Manage products, users, and orders
- **Payment Integration** - PayPal and credit card payments
- **Order Management** - Order tracking and delivery status
- **Responsive Design** - Mobile-friendly interface

## 🛠️ Tech Stack

- **Frontend:** React, Redux Toolkit, React Bootstrap
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JWT (JSON Web Tokens)
- **Payment:** PayPal API
- **File Upload:** Multer

## ⚡ Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB database
- PayPal developer account

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/proshop.git
cd proshop
```

2. **Install dependencies**
```bash
npm install
cd frontend
npm install
```

3. **Environment Setup**
Create a `.env` file in the root directory:
```env
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PAYPAL_CLIENT_ID=your_paypal_client_id
PAGINATION_LIMIT=8
```

4. **Seed Database** (Optional)
```bash
npm run data:import
```

5. **Run the Application**
```bash
npm run dev
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## 📝 Sample Login Credentials

```
Admin Account:
Email: admin@email.com
Password: 123456

Customer Account:
Email: john@email.com
Password: 123456
```

## 🔧 Available Scripts

- `npm run dev` - Run both frontend and backend concurrently
- `npm run server` - Run backend only
- `npm run client` - Run frontend only
- `npm run data:import` - Import sample data
- `npm run data:destroy` - Remove all data

## 📱 API Endpoints

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)

### Users
- `POST /api/users/auth` - Login user
- `POST /api/users` - Register user
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders/myorders` - Get user orders
- `GET /api/orders/:id` - Get order by ID

## 📦 Deployment

1. **Build frontend**
```bash
cd frontend
npm run build
```

2. **Deploy to your preferred platform** (Heroku, Vercel, etc.)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

⭐ **Star this repo if you find it helpful!**
