<html>
<body>
<!--StartFragment--><html><head></head><body><h1>The HippoExchange API Documentation</h1>
<p>Welcome to the official backend API documentation for The HippoExchange. This guide is for frontend and backend developers, providing a clear reference for all available endpoints and data structures.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Getting Started
<ul>
<li>Base URL</li>
<li>Authentication</li>
<li>Standard Responses</li>
</ul>
</li>
<li>API Endpoints
<ul>
<li>Users</li>
<li>Assets</li>
<li>Image Upload</li>
<li>Maintenance</li>
</ul>
</li>
<li>Clerk Webhooks (For Backend Developers)</li>
<li>Admin &amp; Seeding (For Development)</li>
</ol>
<hr>
<h2>Getting Started</h2>
<h3>Base URL</h3>

Environment | Base URL
-- | --
Local Development | http://localhost:8080/swagger
Production | https://api.thehippoexchange.com/swagger


<p><strong>Success Response (204 No Content):</strong> Indicates the deletion was successful.</p>
<hr>
<h2>Clerk Webhooks (For Backend Developers)</h2>
<h4><code>POST /api/webhooks/clerk</code></h4>
<p><strong>Description:</strong> Receives webhook events from Clerk to create, update, or delete users in the application database, keeping them in sync.</p>
<p><strong>Authentication:</strong> Secured by Clerk's webhook signature (handled by Clerk).</p>
<p><strong>Event Types Handled:</strong> <code>user.created</code>, <code>user.updated</code>, <code>user.deleted</code>.</p>
<hr>
<h2>Admin &amp; Seeding (For Development)</h2>
<p>These endpoints are for setting up a local development environment with realistic test data.</p>
<h4><code>POST /api/admin/seed</code></h4>
<p><strong>Description:</strong> Seeds the database with 3 demo users and their associated assets and maintenance records. This is idempotent; it clears old demo data before adding new data.</p>
<hr>
<h4><code>DELETE /api/admin/seed</code></h4>
<p><strong>Description:</strong> Removes only the demo data from the database. Other user data is unaffected.</p>
<hr>
<h4><code>GET /api/admin/seed/status</code></h4>
<p><strong>Description:</strong> Checks if demo data currently exists in the database and returns a summary.</p>
<hr>
<p><strong>Last Updated:</strong> 2025-10-05</p></body></html><!--EndFragment-->
</body>
</html># The HippoExchange API Documentation

Welcome to the official backend API documentation for The HippoExchange. This guide is for frontend and backend developers, providing a clear reference for all available endpoints and data structures.

---

## Table of Contents

1. Getting Started
   - Base URL
   - Authentication
   - Standard Responses
2. API Endpoints
   - Users
   - Assets
   - Image Upload
   - Maintenance
3. Clerk Webhooks (For Backend Developers)
4. Admin & Seeding (For Development)

---

## Getting Started

### Base URL

| Environment | Base URL |
|-------------|----------|
| Local Development | `http://localhost:8080/swagger` |
| Production | `https://api.thehippoexchange.com/swagger` |

All API endpoints are relative to the base URL.

### Authentication

Most endpoints require authentication to identify the user. This is done by passing the user's Clerk User ID in a custom request header.

| Header Name | Value |
|-------------|-------|
| `X-User-Id` | `user_...` (The user's Clerk ID) |

Requests to protected endpoints without this header will receive a `401 Unauthorized` error.

**Example Request Header:**

```http
X-User-Id: user_33UeIDzYloCoZABaaCR1WPmV7MT
Content-Type: application/json
```

**Demo User IDs for Testing:**

You can use these IDs after seeding the database (see Admin & Seeding section).

| User | Role | Clerk User ID |
|------|------|---------------|
| John Smith | Homeowner | `user_33UeIDzYloCoZABaaCR1WPmV7MT` |
| Jane Doe | Hobbyist | `user_33UeKv6eNbmLb2HClHd1PN51AZ5` |
| Bob Builder | Contractor | `user_33UeOCZ7LGxjHJ8dkwnAIozslO0` |

### Standard Responses

- **Success:** Successful requests will return a `2xx` status code.
- **Client Error:** Invalid requests (e.g., missing parameters, auth failure) will return a `4xx` status code.
- **Server Error:** Internal server issues will return a `5xx` status code.

---

## API Endpoints

### Users

The User resource represents the application's users, synced from Clerk.

#### `GET /users`

**Description:** Retrieves a list of all users in the database.

**Authentication:** None required.

**Success Response (200 OK):** A JSON array of user objects.

---

#### `GET /users/{userId}`

**Description:** Retrieves a single user by their Clerk ID.

**Authentication:** None required.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | string | Yes | The ClerkId of the user. |

**Success Response (200 OK):** A single user object.

---

#### `PATCH /users/{userId}`

**Description:** Updates the profile information (phone number and address) for the authenticated user.

**Authentication:** Required. The `X-User-Id` header must match the `{userId}` in the URL.

**Request Body:**

```json
{
  "phoneNumber": "+1-555-0101",
  "address": {
    "street": "123 Maple Street",
    "city": "Springfield",
    "state": "IL",
    "postalCode": "62701",
    "country": "USA"
  }
}
```

**Success Response (200 OK):**

```json
{
  "message": "Profile updated successfully."
}
```

---

### Assets

The Asset resource represents a physical item owned by a user.

#### `POST /assets`

**Description:** Creates a new asset for the authenticated user.

**Authentication:** Required.

**Request Body:**

```json
{
    "itemName": "Push Lawn Mower",
    "brandName": "Honda",
    "category": "Lawn & Garden",
    "purchaseDate": "2023-07-03T00:00:00Z",
    "purchaseCost": 449.99,
    "currentLocation": "Garage - Left Side",
    "images": ["https://via.placeholder.com/400x300?text=Honda+Lawn+Mower"],
    "conditionDescription": "Good condition, well-maintained.",
    "status": "available",
    "favorite": true
}
```

**Success Response (201 Created):** The newly created asset object, including its database Id.

---

#### `GET /assets`

**Description:** Retrieves all assets owned by the authenticated user.

**Authentication:** Required.

**Success Response (200 OK):** A JSON array of the user's asset objects.

---

#### `GET /assets/{assetId}`

**Description:** Retrieves a specific asset by its ID.

**Authentication:** Required. User must be the owner of the asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string | Yes | The database ID of the asset. |

**Success Response (200 OK):** A single asset object.

---

#### `PUT /assets/{assetId}`

**Description:** Updates an existing asset.

**Authentication:** Required. User must be the owner of the asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string | Yes | The database ID of the asset. |

**Request Body:** A JSON object with the asset fields to update.

**Success Response (204 No Content):** Indicates the update was successful.

---

#### `DELETE /assets/{assetId}`

**Description:** Deletes an asset.

**Authentication:** Required. User must be the owner of the asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string | Yes | The database ID of the asset. |

**Success Response (204 No Content):** Indicates the deletion was successful.

---

### Image Upload

The HippoExchange API provides a dedicated endpoint for uploading images for assets. This allows you to host images externally and then reference them by URL when creating or updating an asset.

#### `POST /assets/upload-image`

**Description:** Uploads an image file and returns a secure URL for the hosted image.

**Authentication:** No `X-User-Id` header is required for this specific endpoint.

**Request Body:**

The request must be sent as `multipart/form-data` with a single file.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | file | Yes | The image file to upload. |

**Success Response (200 OK):**

A JSON object containing the secure URL of the uploaded image.

```json
{
  "url": "https://res.cloudinary.com/..."
}
```

**Error Responses:**

- **400 Bad Request:** If no file is uploaded.
- **500 Internal Server Error:** If the image upload fails for any reason.

**Workflow Example:**

1. **Upload the image:** Make a POST request to `/assets/upload-image` with the image file.
2. **Get the URL:** Receive the JSON response and extract the `url` value.
3. **Use the URL in an asset:** When you create or update an asset, add the URL to the `images` array in the request body of the `POST /assets` or `PUT /assets/{assetId}` endpoint.

```json
{
  "itemName": "Push Lawn Mower",
  "brandName": "Honda",
  ...
  "images": ["https://res.cloudinary.com/..."],
  ...
}
```

---

### Maintenance

The Maintenance resource represents a maintenance task or record for an Asset.

#### `POST /maintenance`

**Description:** Creates a new maintenance record for an asset.

**Authentication:** Required. User must own the associated asset.

**Request Body:**

```json
{
    "assetId": "673c68b739d8b2e1b3d8e4a1",
    "brandName": "Honda",
    "productName": "Push Lawn Mower",
    "purchaseLocation": "Home Depot",
    "costPaid": 449.99,
    "maintenanceDueDate": "2026-04-01T00:00:00Z",
    "maintenanceTitle": "Oil Change",
    "maintenanceDescription": "Change engine oil and replace filter.",
    "maintenanceStatus": "pending",
    "preserveFromPrior": false,
    "requiredTools": ["Oil drain pan", "wrench set"],
    "toolLocation": "Garage Toolbox"
}
```

**Success Response (201 Created):** The newly created maintenance object.

---

#### `GET /maintenance`

**Description:** Retrieves all maintenance records for all assets owned by the authenticated user.

**Authentication:** Required.

**Success Response (200 OK):** A JSON array of maintenance objects.

---

#### `GET /assets/{assetId}/maintenance`

**Description:** Retrieves all maintenance records for a single, specific asset.

**Authentication:** Required. User must own the asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string | Yes | The database ID of the asset. |

**Success Response (200 OK):** A JSON array of maintenance objects for that asset.

---

#### `GET /maintenance/{maintenanceId}`

**Description:** Retrieves a single maintenance record by its ID.

**Authentication:** Required. User must own the associated asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `maintenanceId` | string | Yes | The database ID of the maintenance record. |

**Success Response (200 OK):** A single maintenance object.

---

#### `PUT /maintenance/{maintenanceId}`

**Description:** Updates a maintenance record.

**Authentication:** Required. User must own the associated asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `maintenanceId` | string | Yes | The database ID of the maintenance record. |

**Request Body:** The complete maintenance object with updated fields.

**Success Response (204 No Content):** Indicates the update was successful.

---

#### `DELETE /maintenance/{maintenanceId}`

**Description:** Deletes a maintenance record.

**Authentication:** Required. User must own the associated asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `maintenanceId` | string | Yes | The database ID of the maintenance record. |

**Success Response (204 No Content):** Indicates the deletion was successful.

---

## Clerk Webhooks (For Backend Developers)

#### `POST /api/webhooks/clerk`

**Description:** Receives webhook events from Clerk to create, update, or delete users in the application database, keeping them in sync.

**Authentication:** Secured by Clerk's webhook signature (handled by Clerk).

**Event Types Handled:** `user.created`, `user.updated`, `user.deleted`.

---

## Admin & Seeding (For Development)

These endpoints are for setting up a local development environment with realistic test data.

#### `POST /api/admin/seed`

**Description:** Seeds the database with 3 demo users and their associated assets and maintenance records. This is idempotent; it clears old demo data before adding new data.

---

#### `DELETE /api/admin/seed`

**Description:** Removes only the demo data from the database. Other user data is unaffected.

---

#### `GET /api/admin/seed/status`

**Description:** Checks if demo data currently exists in the database and returns a summary.

---

**Last Updated:** 2025-10-05