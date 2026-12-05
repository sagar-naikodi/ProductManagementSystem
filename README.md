# Product's — REST API & Inventory Management

A 4-tier RESTful API and modern dashboard built with **Spring Boot 4**, **Java 21**, **Spring Data JPA**, and **MySQL**, adhering to layered architecture principles and clean code practices. All prices are in Indian Rupees (₹ INR).

---

## 🏗️ Architecture Layers

* **Layer 1: Presentation Layer** – `ProductController`, `GlobalExceptionHandler`
* **Layer 2: Business Logic Layer** – `ProductService`, `ProductServiceImpl` (with low-stock threshold monitoring at $< 10$ units)
* **Layer 3: Persistence Layer** – `ProductRepository` (Spring Data JPA custom query methods)
* **Layer 4: Database Layer** – MySQL schema (`Products` table) configured in `schema.sql` and `application.properties`

---

## 🚀 Quick Start

### 1. Database Configuration
Ensure MySQL is running on `localhost:3306` with database `product_db`:
```sql
CREATE DATABASE IF NOT EXISTS product_db;
```
Configure your credentials in `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/product_db
spring.datasource.username=root
spring.datasource.password=your_password
```

### 2. Run the Application
* **In VS Code:** Open `ProductmanagementApplication.java` and click **Run**, or press `F5`.
* **Using Maven Wrapper:**
  ```powershell
  .\mvnw.cmd spring-boot:run
  ```
The server will start on `http://localhost:8080`.

---

## 📡 API Endpoints Reference

Base URL: `http://localhost:8080/api/v1/products`

| Operation | HTTP Method | Endpoint Link | Request Body | Response Status | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Add Product** | `POST` | `/api/v1/products` | `ProductDTO` (JSON) | `201 Created` | Creates a new product |
| **Get All Products** | `GET` | `/api/v1/products` | None | `200 OK` | Retrieves all products |
| **Get Product By ID** | `GET` | `/api/v1/products/{productId}` | None | `200 OK` | Retrieves single product |
| **Update Product** | `PUT` | `/api/v1/products/{productId}` | `ProductDTO` (JSON) | `200 OK` | Updates existing product |
| **Delete Product** | `DELETE` | `/api/v1/products/{productId}` | None | `204 No Content` | Deletes product by ID |
| **Report: Price** | `GET` | `/api/v1/products/reports/price` | Query: `minPrice` | `200 OK` | Products with price $\ge$ minPrice |
| **Report: Category** | `GET` | `/api/v1/products/reports/category` | Query: `category` | `200 OK` | Products in category (case-insensitive) |
| **Report: Top Stock** | `GET` | `/api/v1/products/reports/top-stock` | Query: `limit` | `200 OK` | Top products by stock descending |

---

## 📝 Detailed Endpoint Specifications

### 1. Add Product
* **Method:** `POST`
* **URL:** `http://localhost:8080/api/v1/products`
* **Headers:** `Content-Type: application/json`
* **Request Body:**
  ```json
  {
    "productName": "Wireless Mechanical Keyboard",
    "category": "Electronics",
    "price": 129.99,
    "quantity": 25
  }
  ```
* **Response Status:** `201 Created`
* **Response Body:**
  ```json
  {
    "productId": 1,
    "productName": "Wireless Mechanical Keyboard",
    "category": "Electronics",
    "price": 129.99,
    "quantity": 25
  }
  ```

---

### 2. Display All Products
* **Method:** `GET`
* **URL:** `http://localhost:8080/api/v1/products`
* **Request Body:** None
* **Response Status:** `200 OK`
* **Response Body:**
  ```json
  [
    {
      "productId": 1,
      "productName": "Wireless Mechanical Keyboard",
      "category": "Electronics",
      "price": 129.99,
      "quantity": 25
    },
    {
      "productId": 2,
      "productName": "USB-C Multiport Hub",
      "category": "Electronics",
      "price": 45.50,
      "quantity": 4
    }
  ]
  ```

---

### 3. Get Product By ID
* **Method:** `GET`
* **URL:** `http://localhost:8080/api/v1/products/1`
* **Request Body:** None
* **Response Status:** `200 OK`
* **Response Body:**
  ```json
  {
    "productId": 1,
    "productName": "Wireless Mechanical Keyboard",
    "category": "Electronics",
    "price": 129.99,
    "quantity": 25
  }
  ```

---

### 4. Update Product
* **Method:** `PUT`
* **URL:** `http://localhost:8080/api/v1/products/1`
* **Headers:** `Content-Type: application/json`
* **Request Body:**
  ```json
  {
    "productName": "Wireless Mechanical Keyboard (RGB Pro)",
    "category": "Electronics",
    "price": 149.99,
    "quantity": 30
  }
  ```
* **Response Status:** `200 OK`
* **Response Body:**
  ```json
  {
    "productId": 1,
    "productName": "Wireless Mechanical Keyboard (RGB Pro)",
    "category": "Electronics",
    "price": 149.99,
    "quantity": 30
  }
  ```

---

### 5. Delete Product
* **Method:** `DELETE`
* **URL:** `http://localhost:8080/api/v1/products/1`
* **Request Body:** None
* **Response Status:** `204 No Content`
* **Response Body:** *(Empty)*

---

### 6. Report: Minimum Price Filter
* **Method:** `GET`
* **URL:** `http://localhost:8080/api/v1/products/reports/price?minPrice=50.00`
* **Request Body:** None
* **Response Status:** `200 OK`
* **Response Body:**
  ```json
  [
    {
      "productId": 1,
      "productName": "Wireless Mechanical Keyboard",
      "category": "Electronics",
      "price": 129.99,
      "quantity": 25
    }
  ]
  ```

---

### 7. Report: Category Filter (Case-Insensitive)
* **Method:** `GET`
* **URL:** `http://localhost:8080/api/v1/products/reports/category?category=electronics`
* **Request Body:** None
* **Response Status:** `200 OK`
* **Response Body:**
  ```json
  [
    {
      "productId": 1,
      "productName": "Wireless Mechanical Keyboard",
      "category": "Electronics",
      "price": 129.99,
      "quantity": 25
    }
  ]
  ```

---

### 8. Report: Top Stock Filter
* **Method:** `GET`
* **URL:** `http://localhost:8080/api/v1/products/reports/top-stock?limit=2`
* **Request Body:** None
* **Response Status:** `200 OK`
* **Response Body:**
  ```json
  [
    {
      "productId": 1,
      "productName": "Wireless Mechanical Keyboard",
      "category": "Electronics",
      "price": 129.99,
      "quantity": 25
    },
    {
      "productId": 3,
      "productName": "Ergonomic Office Chair",
      "category": "Furniture",
      "price": 289.00,
      "quantity": 15
    }
  ]
  ```

---

## ⚠️ Error Handling & Validations

### 1. Validation Error (`400 Bad Request`)
Triggered when fields fail Jakarta validations (e.g. empty strings, `price <= 0.00`, or `quantity < 0`):
* **Endpoint:** `POST /api/v1/products`
* **Request Body:**
  ```json
  {
    "productName": "",
    "category": "",
    "price": -10.00,
    "quantity": -5
  }
  ```
* **Response Status:** `400 Bad Request`
* **Response Body:**
  ```json
  {
    "timestamp": "2026-11-14T14:30:00.000",
    "status": 400,
    "error": "Validation Failed",
    "message": "Validation failed for one or more fields",
    "fieldErrors": {
      "productName": "Product name is required",
      "category": "Category is required",
      "price": "Price must be greater than 0.00",
      "quantity": "Quantity must be greater than or equal to 0"
    }
  }
  ```

### 2. Not Found Error (`404 Not Found`)
Triggered when querying, updating, or deleting a non-existent ID:
* **Endpoint:** `GET /api/v1/products/99999`
* **Response Status:** `404 Not Found`
* **Response Body:**
  ```json
  {
    "timestamp": "2026-11-14T14:30:00.000",
    "status": 404,
    "error": "Not Found",
    "message": "Product not found with ID: 99999"
  }
  ```

---

## 🧪 Testing Tools Included

* **VS Code REST Client:** Open [products.http](products.http) and click **"Send Request"** above each scenario.
* **Postman:** Import [products.http](products.http) directly into Postman via the **Import** button.
* **Chrome Browser:** Paste any `GET` URL (e.g. `http://localhost:8080/api/v1/products`) directly in the address bar.




  ============================================================================
  Project ScreenShot
  ============================================================================

  Project Interface :

  <img width="1600" height="803" alt="Project Interface" src="https://github.com/user-attachments/assets/e54567b9-c9ab-4bac-aa76-9904a9cf2a5b" />

============================================================================

Product Add Section :
<img width="1910" height="926" alt="image" src="https://github.com/user-attachments/assets/ae0f7157-d653-4f82-be47-a5e48fc758f9" />

============================================================================

Product Report :

<img width="1915" height="928" alt="image" src="https://github.com/user-attachments/assets/d306ff31-ddec-4995-8c01-dbe77376ae42" />

============================================================================

Delete Product :

<img width="1917" height="930" alt="image" src="https://github.com/user-attachments/assets/269dfbd0-38da-4da8-9365-db3170dd9d67" />

============================================================================

LowStock Report :

<img width="1917" height="927" alt="image" src="https://github.com/user-attachments/assets/ffb8402b-2a3e-4093-8779-ef975eba621b" />

============================================================================




