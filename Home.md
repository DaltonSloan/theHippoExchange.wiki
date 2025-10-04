<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Backend API Documentation</h1>
<p>Welcome to the official backend API documentation. This guide is intended for frontend developers (Web &amp; Mobile) and backend developers to provide a clear, simple, and accurate reference for all available endpoints and data structures.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#getting-started">Getting Started</a>
<ul>
<li><a href="https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#base-url">Base URL</a></li>
<li><a href="https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#authentication">Authentication</a></li>
<li><a href="https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#standard-responses">Standard Responses</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#api-endpoints">API Endpoints</a>
<ul>
<li><a href="https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#users">Users</a></li>
<li><a href="https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#products">Products</a></li>
<li><a href="https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#orders">Orders</a></li>
</ul>
</li>
</ol>
<hr>
<h2>Getting Started</h2>
<h3>Base URL</h3>
<p>All API endpoints are relative to the following base URL:</p>
<pre><code>https://api.yourdomain.com/v1
</code></pre>
<h3>Authentication</h3>
<p>All requests to the API must be authenticated. Authentication is handled via an API key passed in the request headers.</p>

Header Name | Value
-- | --
Authorization | Bearer YOUR_API_KEY


<p><strong>Success Response (200 OK):</strong></p>
<pre><code class="language-json">{
  "data": {
    "orderId": "ord_u1v2w3x4",
    "userId": "usr_a1b2c3d4",
    "status": "shipped",
    "totalAmount": 141.97,
    "items": [
        {
          "productId": "prod_m3n4o5p6",
          "name": "Wireless Mouse",
          "quantity": 2,
          "price": 25.99
        },
        {
          "productId": "prod_q7r8s9t0",
          "name": "Mechanical Keyboard",
          "quantity": 1,
          "price": 89.99
        }
    ],
    "shippingAddress": "123 Main St, Anytown, USA 12345",
    "createdAt": "2025-10-03T19:04:00Z",
    "updatedAt": "2025-10-04T10:00:00Z"
  }
}
</code></pre>
<hr>
<p><strong>Last Updated:</strong> 2025-10-03</p></body></html><!--EndFragment-->
</body>
</html># Backend API Documentation

Welcome to the official backend API documentation. This guide is intended for frontend developers (Web & Mobile) and backend developers to provide a clear, simple, and accurate reference for all available endpoints and data structures.

---

## Table of Contents

1. [[Getting Started](https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#getting-started)](#getting-started)
   - [[Base URL](https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#base-url)](#base-url)
   - [[Authentication](https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#authentication)](#authentication)
   - [[Standard Responses](https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#standard-responses)](#standard-responses)
2. [[API Endpoints](https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#api-endpoints)](#api-endpoints)
   - [[Users](https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#users)](#users)
   - [[Products](https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#products)](#products)
   - [[Orders](https://claude.ai/chat/3b081774-8b76-4fd9-a039-bb61d4e954c6#orders)](#orders)

---

## Getting Started

### Base URL

All API endpoints are relative to the following base URL:

```
https://api.yourdomain.com/v1
```

### Authentication

All requests to the API must be authenticated. Authentication is handled via an API key passed in the request headers.

| Header Name | Value |
|-------------|-------|
| `Authorization` | `Bearer YOUR_API_KEY` |

Replace `YOUR_API_KEY` with the key provided to your team. Requests without a valid API key will receive a `401 Unauthorized` error.

**Example Request Header:**

```http
Authorization: Bearer abc123def456ghi789
Content-Type: application/json
```

### Standard Responses

- **Success:** Successful requests will return a `2xx` status code.
- **Client Error:** Invalid requests (e.g., missing parameters) will return a `4xx` status code.
- **Server Error:** Internal server issues will return a `5xx` status code.

All error responses will follow this format:

```json
{
  "error": {
    "status": 404,
    "message": "Resource not found."
  }
}
```

---

## API Endpoints

### Users

The User resource represents the application's users.

#### `GET /users`

**Description:** Retrieves a paginated list of all users.

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `page` | integer | No | 1 | The page number to retrieve. |
| `limit` | integer | No | 20 | The number of users per page. |

**Success Response (200 OK):**

```json
{
  "data": [
    {
      "userId": "usr_a1b2c3d4",
      "username": "jane_doe",
      "email": "jane.doe@example.com",
      "createdAt": "2025-10-03T18:30:00Z"
    },
    {
      "userId": "usr_e5f6g7h8",
      "username": "john_smith",
      "email": "john.smith@example.com",
      "createdAt": "2025-10-02T11:00:00Z"
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 5,
    "totalUsers": 98
  }
}
```

---

#### `GET /users/{userId}`

**Description:** Retrieves a single user by their unique ID.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | string | Yes | The unique identifier of the user. |

**Success Response (200 OK):**

```json
{
  "data": {
    "userId": "usr_a1b2c3d4",
    "username": "jane_doe",
    "email": "jane.doe@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "createdAt": "2025-10-03T18:30:00Z"
  }
}
```

**Error Response (404 Not Found):**

```json
{
  "error": {
    "status": 404,
    "message": "User not found."
  }
}
```

---

#### `POST /users`

**Description:** Creates a new user.

**Request Body:**

```json
{
  "username": "new_user",
  "email": "new.user@example.com",
  "password": "aVeryStrongPassword123!",
  "firstName": "New",
  "lastName": "User"
}
```

**Success Response (201 Created):**

```json
{
  "data": {
    "userId": "usr_i9j0k1l2",
    "username": "new_user",
    "email": "new.user@example.com",
    "firstName": "New",
    "lastName": "User",
    "createdAt": "2025-10-03T19:04:00Z"
  }
}
```

---

### Products

The Product resource represents items available for sale.

#### `GET /products`

**Description:** Retrieves a list of all available products.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `category` | string | No | Filters products by category. |
| `inStock` | boolean | No | Filters for products that are in stock. |

**Success Response (200 OK):**

```json
{
  "data": [
    {
      "productId": "prod_m3n4o5p6",
      "name": "Wireless Mouse",
      "price": 25.99,
      "stock": 150,
      "category": "electronics"
    },
    {
      "productId": "prod_q7r8s9t0",
      "name": "Mechanical Keyboard",
      "price": 89.99,
      "stock": 75,
      "category": "electronics"
    }
  ]
}
```

---

#### `GET /products/{productId}`

**Description:** Retrieves a single product by its unique ID.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `productId` | string | Yes | The unique identifier of the product. |

**Success Response (200 OK):**

```json
{
  "data": {
    "productId": "prod_m3n4o5p6",
    "name": "Wireless Mouse",
    "description": "An ergonomic wireless mouse with a long-lasting battery.",
    "price": 25.99,
    "stock": 150,
    "category": "electronics",
    "imageUrl": "https://cdn.yourdomain.com/images/mouse.jpg"
  }
}
```

---

### Orders

The Order resource represents a user's purchase.

#### `POST /orders`

**Description:** Creates a new order for the authenticated user. The user is identified via the Authorization token.

**Request Body:**

```json
{
  "items": [
    {
      "productId": "prod_m3n4o5p6",
      "quantity": 2
    },
    {
      "productId": "prod_q7r8s9t0",
      "quantity": 1
    }
  ],
  "shippingAddress": "123 Main St, Anytown, USA 12345"
}
```

**Success Response (201 Created):**

```json
{
  "data": {
    "orderId": "ord_u1v2w3x4",
    "userId": "usr_a1b2c3d4",
    "status": "pending",
    "totalAmount": 141.97,
    "createdAt": "2025-10-03T19:04:00Z"
  }
}
```

---

#### `GET /orders/{orderId}`

**Description:** Retrieves a specific order. Users can only retrieve their own orders.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `orderId` | string | Yes | The unique identifier of the order. |

**Success Response (200 OK):**

```json
{
  "data": {
    "orderId": "ord_u1v2w3x4",
    "userId": "usr_a1b2c3d4",
    "status": "shipped",
    "totalAmount": 141.97,
    "items": [
        {
          "productId": "prod_m3n4o5p6",
          "name": "Wireless Mouse",
          "quantity": 2,
          "price": 25.99
        },
        {
          "productId": "prod_q7r8s9t0",
          "name": "Mechanical Keyboard",
          "quantity": 1,
          "price": 89.99
        }
    ],
    "shippingAddress": "123 Main St, Anytown, USA 12345",
    "createdAt": "2025-10-03T19:04:00Z",
    "updatedAt": "2025-10-04T10:00:00Z"
  }
}
```

---

**Last Updated:** 2025-10-03