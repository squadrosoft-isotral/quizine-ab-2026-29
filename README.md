# Quizine - Complete Project Documentation

## Project Overview
**Quizine** is a web-based Restaurant Management System that allows customers to browse food items, place orders through a shopping cart, make table reservations, and provide feedback. The system includes an admin dashboard for managing users, viewing orders, and monitoring feedback.

## Technology Stack
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Backend**: PHP 7.x/8.x
- **Database**: MySQL (via mysqli)
- **Server**: XAMPP (Apache + MySQL)
- **External Libraries**: Font Awesome 6.7.2 (CDN)

## Database Schema

### Database Name: `restaurant_db`

### Table 1: `users`
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Table 2: `orders`
```sql
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    food_name VARCHAR(255) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL,
    total_price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Table 3: `feedback`
```sql
CREATE TABLE feedback (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Project Structure

```
restuarant_management/
│
├── index.php                      # Entry point (redirects to login)
├── db_connection.php             # Root level database connection
├── README.md                     # Basic readme
│
├── controllers/
│   └── UserController.php        # MVC controller for user actions
│
├── models/
│   └── db_connection.php         # Model level database connection
│
└── views/                        # All view files
    ├── index.php                 # Main homepage (food menu)
    ├── login.php                 # User/Admin login page
    ├── register.php              # User registration page
    ├── admin.php                 # Admin dashboard
    ├── categories.php            # Food categories display
    ├── food.php                  # Food items listing
    ├── order.php                 # Order history display
    ├── confirm_order.php         # Order confirmation handler
    ├── order-success.php         # Order success page
    ├── payment.php               # Payment form page
    ├── table.php                 # Table reservation system
    ├── feedback.php              # Customer feedback form
    ├── logout.php                # Logout handler
    ├── food-search.php           # Food search functionality
    │
    ├── css/
    │   ├── style.css             # Main stylesheet (617 lines)
    │   ├── order.css             # Order page specific styles
    │   └── table.css             # Table reservation styles
    │
    ├── js/
    │   └── script.js             # Frontend JavaScript logic
    │
    └── img/
        ├── logo1.png             # Restaurant logo
        └── food/                 # Food item images
            ├── food1.png         # Pizza
            ├── food2.png         # Burger
            ├── food3.png         # Sandwich
            └── food4.png         # Cold coffee
```

## File-by-File Breakdown

### Root Level Files

#### 1. `index.php`
**Purpose**: Application entry point  
**Functionality**:
- Routes requests to UserController
- Default method: login
- Uses MVC pattern to separate concerns

```php
<?php
$controller = 'UserController';
$method = 'login';
require_once "controllers/$controller.php";
$obj = new $controller();
$obj->$method();
?>
```

#### 2. `db_connection.php`
**Purpose**: Database connection configuration  
**Configuration**:
- Host: localhost
- Username: root
- Password: (empty)
- Database: restaurant_db
- Connection method: mysqli

### Controllers

#### `controllers/UserController.php`
**Purpose**: MVC Controller for user routing  
**Methods**:
- `login()`: Loads login view

### Views

#### 1. `views/index.php` - Homepage/Main Menu
**Features**:
- Navigation bar with logo and menu links
- Search functionality for food items
- Featured food categories (Pizza, Burger, Sandwich)
- Food menu grid with 4 items (Pizza, Burger, Sandwich, Cold Coffee)
- Shopping cart with dropdown functionality
- Add to cart functionality with quantity selection
- Footer with social media links

**Key Data Attributes**:
Each food item has:
- `data-name`: Food name
- `data-price`: Price in tk (Taka)
- `data-img`: Image path

**Sample Food Items**:
- Pizza: 500tk
- Burger: 400tk
- Sandwich: 300tk
- Cold Coffee: 100tk

#### 2. `views/login.php` - Login Page
**Features**:
- Email and password validation
- Admin login (hardcoded):
  - Email: admin@gmail.com
  - Password: admin123
  - Redirects to admin.php
- User login (database validation):
  - Password verification using password_verify()
  - Session management (user_id, email, name)
  - Redirects to index.php
- Server-side validation with error messages
- Link to registration page

**Security**:
- Input sanitization (FILTER_SANITIZE_EMAIL)
- Email format validation
- Password hashing verification
- Prepared statements for SQL queries

#### 3. `views/register.php` - Registration Page
**Features**:
- Full name, email, phone, password input fields
- Client-side validation via JavaScript (valForm())
- Server-side validation
- Password hashing using PASSWORD_DEFAULT
- Prepared statements for secure insertion
- Redirects to login after successful registration

**Validation Rules** (JavaScript):
- Full name: Required
- Email: Valid email format (regex)
- Phone: 10-15 digits
- Password: Minimum 6 characters

#### 4. `views/admin.php` - Admin Dashboard
**Access Control**:
- Session-based authentication
- Requires $_SESSION['admin'] = true
- Redirects unauthorized users to index.php

**Features**:
- Dashboard statistics:
  - Total registered users
  - Total confirmed orders
  - Total revenue (calculated from orders table)
  - Customer feedback count
- User management table:
  - Display all registered users
  - Delete user functionality (with confirmation)
- Feedback display table:
  - Name, email, message, submission time
- Order management overview

**SQL Queries**:
- Count users: `SELECT COUNT(*) as total FROM users`
- Count orders: `SELECT COUNT(*) AS total_orders FROM orders`
- Calculate revenue: `SELECT SUM(total_price) AS total_revenue FROM orders`
- Get feedback: `SELECT name, email, message, submitted_at FROM feedback`

#### 5. `views/order.php` - Order History
**Features**:
- Displays all orders from database
- Order details: food name, price, quantity, total, timestamp
- Payment confirmation button
- Redirects to payment.php

**Query**: `SELECT * FROM orders ORDER BY created_at DESC`

#### 6. `views/confirm_order.php` - Order Processing
**Purpose**: Backend handler for order confirmation  
**Process**:
1. Receives cart data via POST as JSON
2. Decodes JSON cart array
3. Inserts each item into orders table
4. Sets session flag: $_SESSION['order_confirmed'] = true
5. Redirects to order.php

**Security**: Prepared statements with bind_param

#### 7. `views/table.php` - Table Reservation
**Features**:
- Floor plan visualization (8 tables)
- Reservation form:
  - Customer name
  - Table number (dropdown 1-8)
  - Time slot (time input)
- Waitlist display (stored in session)
- Session-based waitlist management

**Session Structure**:
```php
$_SESSION['waitlist'] = [
    ['name' => 'Customer Name', 'time' => 'HH:MM']
];
```

#### 8. `views/feedback.php` - Customer Feedback
**Features**:
- Feedback form (name, email, message)
- Server-side validation
- Success message display
- Stores feedback in database with timestamp
- Real-time error display for validation issues

**Validation**:
- Name: Required
- Email: Required and valid format
- Message: Required

**Database Insert**:
```sql
INSERT INTO feedback (name, email, message, submitted_at) 
VALUES (?, ?, ?, NOW())
```

#### 9. `views/logout.php` - Logout Handler
**Functionality**:
- Clears all session variables
- Destroys session
- Redirects to login.php

#### 10. `views/payment.php` - Payment Form
**Features**:
- Payment interface (UI only)
- Navigation and cart display
- Integration ready for payment gateway

### JavaScript Files

#### `views/js/script.js` - Frontend Logic
**Functions**:

1. **valForm()**: Registration form validation
   - Validates full name, email, phone, password
   - Returns true/false for form submission
   - Displays inline error messages

2. **Shopping Cart Management**:
   - `updateCart()`: Updates cart display, total, and item count
   - `removeItem(index)`: Removes item from cart array
   - Cart toggle on icon click
   - Close cart when clicking outside

3. **Add to Cart**:
   - Event listeners on all "add-to-cart" buttons
   - Extracts data attributes (name, price, img)
   - Gets quantity from input field
   - Pushes to cartItems array
   - Updates cart display

4. **Order Confirmation**:
   - Validates cart is not empty
   - Serializes cartItems to JSON
   - Sets hidden input value
   - Submits form to confirm_order.php

**Cart Structure**:
```javascript
cartItems = [
    { name: "Pizza", price: 500, img: "img/food/food1.png", qty: 2 }
];
```

### CSS Files

#### `views/css/style.css` - Main Stylesheet
**Sections**:
- Common styles (typography, containers, links)
- Navigation bar (fixed-top, responsive)
- Search section
- Food categories grid (grid-3)
- Food menu layout (grid-2)
- Shopping cart dropdown
- Forms (login, register, feedback)
- Footer with social links
- Admin dashboard styles
- Utility classes (text-center, btn-primary, etc.)

**Key Classes**:
- `.container`: 85% width, auto margin
- `.grid-2`: 2-column grid layout
- `.grid-3`: 3-column grid layout
- `.btn-primary`: Primary action button
- `.shopping-cart`: Cart icon and badge
- `.cart-content`: Dropdown cart display

## User Flow Diagrams

### Customer Journey
1. **Landing** → index.php (redirects to login)
2. **Login** → login.php
   - Enter credentials
   - If valid → views/index.php (homepage)
3. **Browse Food** → views/index.php
   - View food items
   - Add items to cart
4. **Checkout** → Click "Confirm Order" in cart
   - Submits to confirm_order.php
   - Redirects to order.php
5. **Payment** → Click "Payment" button
   - Goes to payment.php
6. **Additional Features**:
   - Table reservation: table.php
   - Feedback: feedback.php
7. **Logout** → logout.php

### Admin Journey
1. **Login** → login.php with admin credentials
2. **Dashboard** → admin.php
   - View statistics
   - Manage users (delete)
   - View feedback
   - View orders
3. **Logout** → logout.php

## Authentication System

### User Authentication
- **Method**: Session-based authentication
- **Password Storage**: Hashed using `password_hash()` with PASSWORD_DEFAULT
- **Password Verification**: `password_verify()`
- **Session Variables**:
  - `$_SESSION['user_id']`
  - `$_SESSION['email']`
  - `$_SESSION['name']`

### Admin Authentication
- **Method**: Hardcoded credentials (not best practice)
- **Credentials**:
  - Email: admin@gmail.com
  - Password: admin123 (plain text comparison)
- **Session Variables**:
  - `$_SESSION['admin']` = true
  - `$_SESSION['email']`
- **Access Control**: Check session variable at page top

## Setup Instructions

### Prerequisites
1. XAMPP (or WAMP/MAMP/LAMP)
2. PHP 7.x or 8.x
3. MySQL 5.7 or higher

### Installation Steps

#### Step 1: Install XAMPP
- Download from https://www.apachefriends.org/
- Install to default location (C:\xampp on Windows)

#### Step 2: Create Project Directory
```
Create folder: C:\xampp\htdocs\restuarant_management
```

#### Step 3: Database Setup
1. Start Apache and MySQL in XAMPP Control Panel
2. Access phpMyAdmin: http://localhost/phpmyadmin
3. Create database:
```sql
CREATE DATABASE restaurant_db;
```

4. Create tables:
```sql
USE restaurant_db;

-- Users table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Orders table
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    food_name VARCHAR(255) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL,
    total_price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Feedback table
CREATE TABLE feedback (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Step 4: Project Files Structure
Create the exact folder structure as shown in "Project Structure" section above.

#### Step 5: Database Connection Configuration
Both `db_connection.php` files should have:
```php
<?php
$host = 'localhost';
$user = 'root';
$password = '';
$database = 'restaurant_db';

$conn = new mysqli($host, $user, $password, $database);

if ($conn->connect_error) {
    die('Connection failed: ' . $conn->connect_error);
}
?>
```

#### Step 6: Add Food Images
Place food images in `views/img/food/` folder:
- food1.png (Pizza)
- food2.png (Burger)
- food3.png (Sandwich)
- food4.png (Cold Coffee)

Add logo:
- views/img/logo1.png

#### Step 7: File Permissions
Ensure all PHP files have read/write permissions.

#### Step 8: Test the Application
1. Start XAMPP (Apache + MySQL)
2. Access: http://localhost/restuarant_management/
3. Should redirect to login page
4. Register a new user or use admin credentials

## Important URLs

- **Entry Point**: http://localhost/restuarant_management/
- **Login**: http://localhost/restuarant_management/views/login.php
- **Register**: http://localhost/restuarant_management/views/register.php
- **Homepage**: http://localhost/restuarant_management/views/index.php
- **Admin Dashboard**: http://localhost/restuarant_management/views/admin.php
- **Orders**: http://localhost/restuarant_management/views/order.php
- **Table Reservations**: http://localhost/restuarant_management/views/table.php
- **Feedback**: http://localhost/restuarant_management/views/feedback.php

## Default Admin Credentials
```
Email: admin@gmail.com
Password: admin123
```

## Key Features Summary

### Customer Features
1. **User Registration & Login**
   - Secure password hashing
   - Email validation
   - Session management

2. **Food Browsing**
   - Visual food menu
   - Category display
   - Search functionality

3. **Shopping Cart**
   - Add/remove items
   - Quantity adjustment
   - Real-time total calculation
   - Persistent cart in session

4. **Order Management**
   - Order confirmation
   - Order history
   - Payment gateway integration ready

5. **Table Reservation**
   - Visual floor plan
   - Time slot selection
   - Waitlist management

6. **Feedback System**
   - Submit feedback
   - Validation
   - Stored in database

### Admin Features
1. **Dashboard Analytics**
   - User count
   - Order count
   - Revenue calculation
   - Feedback count

2. **User Management**
   - View all users
   - Delete users

3. **Feedback Monitoring**
   - View all customer feedback
   - Read messages and contact info

4. **Order Tracking**
   - View all orders
   - Order details

## Code Patterns & Conventions

### PHP Conventions
- Session start at top of pages requiring authentication
- Prepared statements for all database queries
- Server-side validation for all forms
- Redirects after POST operations (PRG pattern)
- Error display using inline spans

### JavaScript Conventions
- Event delegation where applicable
- DOM manipulation using vanilla JavaScript
- Form validation before submission
- Local array storage for cart items

### CSS Conventions
- Mobile-first approach
- Grid-based layouts (grid-2, grid-3)
- Reusable utility classes
- Consistent spacing and typography

### Security Measures
1. **SQL Injection Prevention**: Prepared statements
2. **XSS Prevention**: htmlspecialchars() on output
3. **Password Security**: password_hash() and password_verify()
4. **Input Validation**: Both client and server-side
5. **Session Management**: Proper session handling
6. **Access Control**: Session-based authentication checks

## Common Issues & Solutions

### Issue 1: Database Connection Failed
**Solution**: 
- Check XAMPP MySQL is running
- Verify database name is 'restaurant_db'
- Check credentials in db_connection.php

### Issue 2: Images Not Loading
**Solution**:
- Verify image paths are correct
- Check images exist in views/img/food/
- Use absolute paths: /restuarant_management/views/img/...

### Issue 3: Cart Not Working
**Solution**:
- Check JavaScript console for errors
- Verify script.js is loaded
- Check data attributes on food items

### Issue 4: Login Redirects Not Working
**Solution**:
- Check session_start() at top of pages
- Verify header redirects have exit() after them
- Check file paths in header Location

### Issue 5: Admin Page Access Denied
**Solution**:
- Use exact credentials: admin@gmail.com / admin123
- Check session variable $_SESSION['admin']
- Verify redirect logic in login.php

## Extension Ideas

### For AI Agent Implementation
When rebuilding this project, consider these enhancements:

1. **Database Improvements**
   - Foreign keys for data integrity
   - User roles table (customer, admin, staff)
   - Food items table (instead of hardcoded)
   - Order-items relationship table

2. **Security Enhancements**
   - Move admin credentials to database
   - Implement role-based access control (RBAC)
   - Add CSRF tokens to forms
   - Input sanitization library

3. **Feature Additions**
   - Payment gateway integration (Stripe, PayPal)
   - Email notifications
   - Order status tracking
   - User profile management
   - Food search implementation
   - Category-based filtering

4. **Code Improvements**
   - Complete MVC implementation
   - Use composer for autoloading
   - Environment variables for configuration
   - PDO instead of mysqli
   - API endpoints for AJAX operations

5. **UI Enhancements**
   - Responsive design improvements
   - Loading indicators
   - Toast notifications
   - Image upload for food items
   - Admin CRUD for food menu

## Testing Checklist

### Manual Testing Steps
1. ✓ Register new user
2. ✓ Login with registered user
3. ✓ Browse food items
4. ✓ Add items to cart
5. ✓ Update cart quantities
6. ✓ Remove cart items
7. ✓ Confirm order
8. ✓ View order history
9. ✓ Reserve table
10. ✓ Submit feedback
11. ✓ Login as admin
12. ✓ View dashboard statistics
13. ✓ Delete user
14. ✓ View feedback
15. ✓ Logout

## File Creation Order for AI Agent

To rebuild this project efficiently, create files in this order:

### Phase 1: Database & Configuration
1. Create database and tables
2. Root db_connection.php
3. models/db_connection.php

### Phase 2: Core Structure
4. index.php (entry point)
5. controllers/UserController.php

### Phase 3: Authentication Views
6. views/login.php
7. views/register.php
8. views/logout.php

### Phase 4: Main Application Views
9. views/index.php (homepage/menu)
10. views/food.php
11. views/categories.php

### Phase 5: Order System
12. views/confirm_order.php (backend handler)
13. views/order.php
14. views/payment.php
15. views/order-success.php

### Phase 6: Additional Features
16. views/table.php
17. views/feedback.php
18. views/food-search.php

### Phase 7: Admin Panel
19. views/admin.php

### Phase 8: Frontend Assets
20. views/js/script.js
21. views/css/style.css
22. views/css/order.css
23. views/css/table.css

### Phase 9: Images
24. Add all images to views/img/ and views/img/food/

## Summary
This is a functional restaurant management system built with PHP and MySQL. It demonstrates:
- Basic MVC pattern
- Session management
- CRUD operations
- Shopping cart functionality
- Admin dashboard
- Form validation
- Security best practices

The system is ready for deployment in a XAMPP environment and can be extended with additional features as needed. The codebase is straightforward and well-suited for educational purposes or as a foundation for a more complex system.

---

**Project Course**: Web Technology  
**Instructor**: Khairul Alom Robin  
**Academic Year**: Spring 2024-25

---

## Quick Start Command Summary

```bash
# For rebuilding this project, follow these steps:

# 1. Install XAMPP
# 2. Create directory
mkdir C:\xampp\htdocs\restuarant_management

# 3. Copy all project files to the directory

# 4. Create database and tables using SQL commands above

# 5. Start Apache and MySQL in XAMPP

# 6. Access the application
http://localhost/restuarant_management/

# 7. Register a new user or login as admin
```

This documentation provides everything needed to rebuild, understand, and extend the restaurant management system.
