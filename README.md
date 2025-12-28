# Electro E-commerce Website

A complete, production-ready E-commerce website built with Django, Django REST Framework, PostgreSQL, and Stripe payment integration.

## Features

### User System
- Custom User Model with phone and address
- JWT Authentication
- Registration, Login, Logout
- Password Reset
- User Profile Management

### Product System
- Category and Sub-Category Management
- Product CRUD (Admin Panel)
- Multiple Product Images
- Price, Discount, Stock Management
- Product Search & Filter
- Product Details Page

### Cart & Order
- Add to Cart
- Update Quantity
- Remove from Cart
- Checkout System
- Order Management
- Order Status Tracking (Pending, Shipped, Delivered)

### Payment
- Stripe Integration (Test Mode)
- Payment Success & Failure Handling
- Order Confirmation

### Admin Panel
- Full Admin Control
- Order Management
- Product Management
- User Management

### UI & Templates
- Responsive Bootstrap 5 Design
- Landing Page with Featured Products
- Product Store Page
- SEO Friendly Templates

## Tech Stack

- **Backend**: Django 5.2 + Django REST Framework
- **Database**: PostgreSQL (SQLite for development)
- **Authentication**: JWT (djangorestframework-simplejwt)
- **Frontend**: Django Templates + Bootstrap 5 + jQuery
- **Payment**: Stripe (Test Mode)
- **Media**: Django Media Handling
- **Deployment**: Ready for production

## Installation

### Prerequisites
- Python 3.8+
- PostgreSQL (optional, SQLite for dev)
- Stripe Account (for payments)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd electro-master
```

2. Create virtual environment:
```bash
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/Mac
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Environment variables:
Create `.env` file in the root directory:
```env
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3  # or postgresql://user:pass@localhost/db
STRIPE_PUBLIC_KEY=pk_test_your_stripe_public_key
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
```

5. Run migrations:
```bash
python manage.py makemigrations
python manage.py migrate
```

6. Create superuser:
```bash
python manage.py createsuperuser
```

7. Collect static files:
```bash
python manage.py collectstatic
```

8. Run the server:
```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` for the website and `http://127.0.0.1:8000/admin/` for admin panel.

## API Endpoints

### Authentication
- `POST /api/auth/register/` - User registration
- `POST /api/auth/login/` - User login
- `POST /api/auth/token/refresh/` - Refresh JWT token
- `GET /api/auth/profile/` - Get user profile
- `PUT /api/auth/profile/` - Update user profile

### Products
- `GET /api/products/categories/` - List categories
- `GET /api/products/products/` - List products (with search/filter)
- `GET /api/products/products/<id>/` - Product details

### Cart
- `GET /api/cart/items/` - List cart items
- `POST /api/cart/items/` - Add to cart
- `PUT /api/cart/items/<id>/` - Update cart item
- `DELETE /api/cart/items/<id>/` - Remove from cart

### Orders
- `GET /api/orders/` - List user orders
- `GET /api/orders/<id>/` - Order details
- `POST /api/orders/checkout/` - Checkout cart

## Admin Credentials

- **Username**: admin
- **Password**: admin123 (change after first login)

## Deployment

1. Set `DEBUG=False` in `.env`
2. Configure production database
3. Set `ALLOWED_HOSTS` to your domain
4. Use a web server like Nginx + Gunicorn
5. Configure SSL certificate
6. Set up Stripe live keys

## Security

- CSRF Protection enabled
- JWT Authentication
- Permissions and validation
- Secure password hashing
- Input validation and sanitization

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.
