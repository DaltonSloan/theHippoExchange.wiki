# The HippoExchange API Documentation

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
| Local Development | `http://localhost:8080` |
| Production | `https://api.thehippoexchange.com` |

All API endpoints are relative to the base URL.

**Swagger UI Access:**
- Local: `http://localhost:8080/swagger`
- Production: `https://api.thehippoexchange.com/swagger`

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

You can use these IDs after seeding the database (see Admin & Seeding section). The API creates demo users for both Production and Development Clerk environments.

**Production Environment:**

| User | Role | Clerk User ID |
|------|------|---------------|
| John Smith | Homeowner | `user_33UeIDzYloCoZABaaCR1WPmV7MT` |
| Jane Doe | Hobbyist | `user_33UeKv6eNbmLb2HClHd1PN51AZ5` |
| Bob Builder | Contractor | `user_33UeOCZ7LGxjHJ8dkwnAIozslO0` |

**Development Environment:**

| User | Role | Clerk User ID |
|------|------|---------------|
| John Smith | Homeowner | `user_33fKj66bKWI3f60HIg0L1tuUvip` |
| Jane Doe | Hobbyist | `user_33fKlsH9bgC5XJlaOLXcPrrqXQI` |
| Bob Builder | Contractor | `user_33fKntiTjEiZ1S9jXSmTwmqhlAc` |

> **Note:** Use the appropriate Clerk ID based on your current Clerk environment. All users have identical data except for their Clerk ID.

### Standard Responses

#### Success Responses
- **200 OK:** Request successful, returning data
- **201 Created:** Resource successfully created
- **204 No Content:** Request successful, no data to return (typically for updates/deletes)

#### Client Error Responses
- **400 Bad Request:** Invalid request data or missing required fields
- **401 Unauthorized:** Missing or invalid `X-User-Id` header
- **403 Forbidden:** User does not have permission (e.g., trying to access another user's asset)
- **404 Not Found:** Requested resource does not exist

#### Server Error Responses
- **500 Internal Server Error:** Server encountered an error processing the request

**Error Response Format:**

Most errors return a JSON object with details:

```json
{
  "message": "Asset not found"
}
```

---

## API Endpoints

### Data Validation Overview

The API enforces the following validation rules:

**Required Fields:**
- Assets: `itemName` is the only required field when creating an asset
- Maintenance: All fields are optional (defaults will be applied)
- User Profile: All fields are optional when updating profile

**Data Types:**
- **string**: Text fields (empty strings are valid unless marked as required)
- **decimal**: Numeric values with decimal precision for currency (e.g., `449.99`)
- **DateTime**: ISO 8601 format timestamps (e.g., `2023-07-03T00:00:00Z`)
- **boolean**: `true` or `false`
- **string[]**: Arrays of strings (e.g., `["tool1", "tool2"]`)

**Common Field Patterns:**
- Status fields typically use: `"available"`, `"in_repair"`, `"unlisted"` (for assets) or `"pending"`, `"completed"`, `"overdue"` (for maintenance)
- Date fields should use ISO 8601 format in UTC
- Image URLs should be valid HTTP/HTTPS URLs
- Phone numbers are stored as strings without validation

**Update Operations:**
- `PUT` operations require ALL fields to be provided (full replacement)
- `PATCH` operations allow partial updates (only include fields to update)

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

**Error Response (404 Not Found):**

```json
{
  "message": "User not found"
}
```

---

#### `PATCH /users/{userId}`

**Description:** Updates the profile information (phone number and address) for the authenticated user. All fields are optional.

**Authentication:** Required. The `X-User-Id` header must match the `{userId}` in the URL.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | string | Yes | The ClerkId of the user. |

**Request Body:** All fields are optional. Only include fields you want to update.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `phoneNumber` | string | No | User's phone number |
| `address` | object | No | User's address object |
| `address.street` | string | No | Street address |
| `address.city` | string | No | City |
| `address.state` | string | No | State/Province |
| `address.postalCode` | string | No | Postal/ZIP code |
| `address.country` | string | No | Country |

**Request Body Examples:**

Update phone number only:
```json
{
  "phoneNumber": "+1-555-0101"
}
```

Update address only:
```json
{
  "address": {
    "street": "123 Maple Street",
    "city": "Springfield",
    "state": "IL",
    "postalCode": "62701",
    "country": "USA"
  }
}
```

Update both:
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

**Error Responses:**
- **401 Unauthorized:** `X-User-Id` header missing or doesn't match `userId` parameter
- **404 Not Found:** User not found

---

### Assets

The Asset resource represents a physical item owned by a user.

#### `POST /assets`

**Description:** Creates a new asset for the authenticated user.

**Authentication:** Required. The `X-User-Id` header identifies the owner.

**Request Body:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `itemName` | string | **Yes** | - | Name of the asset |
| `brandName` | string | No | `""` | Brand or manufacturer |
| `category` | string | No | `""` | Category classification |
| `purchaseDate` | DateTime | No | `0001-01-01T00:00:00Z` | Date asset was purchased (ISO 8601 format) |
| `purchaseCost` | decimal | No | `0.00` | Purchase price |
| `currentLocation` | string | No | `""` | Where the asset is stored |
| `images` | string[] | No | `[]` | Array of image URLs |
| `conditionDescription` | string | No | `""` | Description of asset condition |
| `status` | string | No | `""` | Status (e.g., "available", "in_repair", "unlisted") |
| `favorite` | boolean | No | `false` | Whether asset is marked as favorite |

**Request Body Example:**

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

**Error Responses:**
- **400 Bad Request:** Missing required field `itemName`
- **401 Unauthorized:** Missing `X-User-Id` header

---

#### `GET /assets`

**Description:** Retrieves all assets owned by the authenticated user.

**Authentication:** Required.

**Success Response (200 OK):** A JSON array of the user's asset objects.

**Error Response (401 Unauthorized):** Missing `X-User-Id` header.

---

#### `GET /assets/{assetId}`

**Description:** Retrieves a specific asset by its ID.

**Authentication:** Required. User must be the owner of the asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string | Yes | The database ID of the asset. |

**Success Response (200 OK):** A single asset object.

**Error Responses:**
- **401 Unauthorized:** Missing `X-User-Id` header
- **403 Forbidden:** User does not own this asset
- **404 Not Found:** Asset not found

---

#### `PUT /assets/{assetId}`

**Description:** Updates an existing asset. All fields must be provided in the request body.

**Authentication:** Required. User must be the owner of the asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string | Yes | The database ID of the asset. |

**Request Body:** All fields are required (full replacement update).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `itemName` | string | Yes | Name of the asset |
| `brandName` | string | Yes | Brand or manufacturer |
| `category` | string | Yes | Category classification |
| `purchaseDate` | DateTime | Yes | Date asset was purchased (ISO 8601 format) |
| `purchaseCost` | decimal | Yes | Purchase price |
| `currentLocation` | string | Yes | Where the asset is stored |
| `images` | string[] | Yes | Array of image URLs |
| `conditionDescription` | string | Yes | Description of asset condition |
| `status` | string | Yes | Status (e.g., "available", "in_repair", "unlisted") |
| `favorite` | boolean | Yes | Whether asset is marked as favorite |

**Request Body Example:**

```json
{
  "itemName": "Push Lawn Mower",
  "brandName": "Honda",
  "category": "Lawn & Garden",
  "purchaseDate": "2023-07-03T00:00:00Z",
  "purchaseCost": 449.99,
  "currentLocation": "Garage - Right Side",
  "images": ["https://via.placeholder.com/400x300?text=Honda+Lawn+Mower"],
  "conditionDescription": "Good condition, recently serviced.",
  "status": "available",
  "favorite": true
}
```

**Success Response (204 No Content):** Indicates the update was successful.

**Error Responses:**
- **400 Bad Request:** Missing required fields
- **401 Unauthorized:** Missing `X-User-Id` header
- **403 Forbidden:** User does not own this asset
- **404 Not Found:** Asset not found

---

#### `DELETE /assets/{assetId}`

**Description:** Deletes an asset.

**Authentication:** Required. User must be the owner of the asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string | Yes | The database ID of the asset. |

**Success Response (204 No Content):** Indicates the deletion was successful.

**Error Responses:**
- **401 Unauthorized:** Missing `X-User-Id` header
- **403 Forbidden:** User does not own this asset
- **404 Not Found:** Asset not found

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
| `file` | file | **Yes** | The image file to upload |

**Supported File Types:** Common image formats (e.g., .jpg, .jpeg, .png, .gif, .webp)

**Success Response (200 OK):**

A JSON object containing the secure URL of the uploaded image.

```json
{
  "url": "https://res.cloudinary.com/dvnhbhrq2/image/upload/v1759632735/dv6hjmskjxp74tuxbxbf.png"
}
```

**Error Responses:**

- **400 Bad Request:** If no file is uploaded or file is empty.
  ```json
  "No file uploaded."
  ```
- **500 Internal Server Error:** If the image upload to Cloudinary fails.
  ```json
  {
    "title": "Internal Server Error",
    "detail": "Image upload failed: [error message]"
  }
  ```

**Workflow Example:**

1. **Upload the image:** Make a POST request to `/assets/upload-image` with the image file.
2. **Get the URL:** Receive the JSON response and extract the `url` value.
3. **Use the URL in an asset:** When you create or update an asset, add the URL to the `images` array in the request body of the `POST /assets` or `PUT /assets/{assetId}` endpoint.

**cURL Example:**

```bash
curl -X POST http://localhost:8080/assets/upload-image \
  -F "file=@/path/to/image.jpg"
```

**Example Usage in Asset Creation:**

```json
{
  "itemName": "Push Lawn Mower",
  "brandName": "Honda",
  "category": "Lawn & Garden",
  "images": ["https://res.cloudinary.com/dvnhbhrq2/image/upload/v1759632735/dv6hjmskjxp74tuxbxbf.png"],
  ...
}
```

**Implementation Note:** This endpoint uses `.DisableAntiforgery()` to allow file uploads from non-form sources.

---

### Maintenance

The Maintenance resource represents a maintenance task or record for an Asset.

#### `GET /maintenance`

**Description:** Retrieves all maintenance records for all assets owned by the authenticated user.

**Authentication:** Required.

**Success Response (200 OK):** A JSON array of maintenance objects.

**Error Response (401 Unauthorized):** Missing `X-User-Id` header.

**Note:** If the user has no assets, this returns an empty array.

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

#### `POST /assets/{assetId}/maintenance`

**Description:** Creates a new maintenance record for a specific asset.

**Authentication:** Required. User must own the associated asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetId` | string | Yes | The database ID of the asset. |

**Request Body:**

> **Important:** The `assetId` is provided in the URL path, **NOT** in the request body.

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `brandName` | string | No | `""` | Brand of the product |
| `productName` | string | No | `""` | Name of the product |
| `purchaseLocation` | string | No | `""` | Where product was purchased |
| `costPaid` | decimal | No | `0.00` | Cost of the product/service |
| `maintenanceDueDate` | DateTime | No | `0001-01-01T00:00:00Z` | When maintenance is due (ISO 8601 format) |
| `maintenanceTitle` | string | No | `""` | Brief title of maintenance task |
| `maintenanceDescription` | string | No | `""` | Detailed description of maintenance |
| `maintenanceStatus` | string | No | `"Pending"` | Status (e.g., "pending", "completed", "overdue") |
| `preserveFromPrior` | boolean | No | `false` | Whether to preserve from prior maintenance |
| `requiredTools` | string[] | No | `[]` | List of tools needed |
| `toolLocation` | string | No | `""` | Where tools are stored |

**Request Body Example:**

```json
{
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

**Error Responses:**
- **401 Unauthorized:** Missing `X-User-Id` header
- **403 Forbidden:** User does not own this asset
- **404 Not Found:** Asset not found

---

#### `GET /maintenance/{maintenanceId}`

**Description:** Retrieves a single maintenance record by its ID.

**Authentication:** Required. User must own the associated asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `maintenanceId` | string | Yes | The database ID of the maintenance record. |

**Success Response (200 OK):** A single maintenance object.

**Error Responses:**
- **401 Unauthorized:** Missing `X-User-Id` header
- **403 Forbidden:** User does not own the asset associated with this maintenance record
- **404 Not Found:** Maintenance record not found

---

#### `PUT /maintenance/{maintenanceId}`

**Description:** Updates a maintenance record. All fields must be provided.

**Authentication:** Required. User must own the associated asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `maintenanceId` | string | Yes | The database ID of the maintenance record. |

**Request Body:** All fields are required (full replacement update).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `brandName` | string | Yes | Brand of the product |
| `productName` | string | Yes | Name of the product |
| `purchaseLocation` | string | Yes | Where product was purchased |
| `costPaid` | decimal | Yes | Cost of the product/service |
| `maintenanceDueDate` | DateTime | Yes | When maintenance is due (ISO 8601 format) |
| `maintenanceTitle` | string | Yes | Brief title of maintenance task |
| `maintenanceDescription` | string | Yes | Detailed description of maintenance |
| `maintenanceStatus` | string | Yes | Status (e.g., "pending", "completed", "overdue") |
| `preserveFromPrior` | boolean | Yes | Whether to preserve from prior maintenance |
| `requiredTools` | string[] | Yes | List of tools needed |
| `toolLocation` | string | Yes | Where tools are stored |

**Request Body Example:**

```json
{
  "brandName": "Honda",
  "productName": "Push Lawn Mower",
  "purchaseLocation": "Home Depot",
  "costPaid": 449.99,
  "maintenanceDueDate": "2026-04-01T00:00:00Z",
  "maintenanceTitle": "Oil Change",
  "maintenanceDescription": "Change engine oil and replace filter. Use SAE 30 oil.",
  "maintenanceStatus": "completed",
  "preserveFromPrior": true,
  "requiredTools": ["Oil drain pan", "wrench set", "funnel"],
  "toolLocation": "Garage Toolbox"
}
```

**Success Response (204 No Content):** Indicates the update was successful.

**Error Responses:**
- **400 Bad Request:** Missing required fields
- **401 Unauthorized:** Missing `X-User-Id` header
- **403 Forbidden:** User does not own the asset associated with this maintenance record
- **404 Not Found:** Maintenance record not found

---

#### `DELETE /maintenance/{maintenanceId}`

**Description:** Deletes a maintenance record.

**Authentication:** Required. User must own the associated asset.

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `maintenanceId` | string | Yes | The database ID of the maintenance record. |

**Success Response (204 No Content):** Indicates the deletion was successful.

**Error Responses:**
- **401 Unauthorized:** Missing `X-User-Id` header
- **403 Forbidden:** User does not own the asset associated with this maintenance record
- **404 Not Found:** Maintenance record not found

---

## Clerk Webhooks (For Backend Developers)

#### `POST /api/webhooks/clerk`

**Description:** Receives webhook events from Clerk to create, update, or delete users in the application database, keeping them in sync.

**Authentication:** Secured by Clerk's webhook signature (handled by Clerk).

**Event Types Handled:** `user.created`, `user.updated`, `user.deleted`.

**Request Body Example:**

```json
{
  "type": "user.created",
  "object": "event",
  "data": {
    "id": "user_123456789",
    "object": "user",
    "username": "genericuser",
    "first_name": "John",
    "last_name": "Doe",
    "email_addresses": [
      {
        "id": "idn_987654321",
        "email_address": "john.doe@example.com",
        "verification": {
          "status": "verified",
          "strategy": "email_code"
        }
      }
    ],
    ...
  }
}
```

---

## Admin & Seeding (For Development)

These endpoints are for setting up a local development environment with realistic test data.

#### `POST /api/admin/seed`

**Description:** Seeds the database with demo users and their associated assets and maintenance records. This operation is idempotent; it clears old demo data before adding new data.

**What Gets Created:**
- **6 demo users** (3 for Production Clerk environment + 3 for Development Clerk environment)
- **5-10 assets per user** (customized to each user's persona)
- **8-15 maintenance records per asset** (with varied statuses: overdue, pending, completed)

**User Personas:**
1. **John Smith** - Homeowner with lawn/garden equipment
2. **Jane Doe** - Hobbyist with workshop tools
3. **Bob Builder** - Contractor with professional equipment

**Success Response (200 OK):**

```json
{
  "message": "Database seeded successfully",
  "demoUsers": [
    {
      "clerkId": "user_33UeIDzYloCoZABaaCR1WPmV7MT",
      "name": "John Smith",
      "persona": "Homeowner"
    },
    {
      "clerkId": "user_33UeKv6eNbmLb2HClHd1PN51AZ5",
      "name": "Jane Doe",
      "persona": "Hobbyist"
    },
    {
      "clerkId": "user_33UeOCZ7LGxjHJ8dkwnAIozslO0",
      "name": "Bob Builder",
      "persona": "Contractor"
    }
  ]
}
```

**Command Line Alternative:**

You can also seed the database using the command line:

```bash
dotnet run --project src/HippoExchange.Api seed
```

---

#### `DELETE /api/admin/seed`

**Description:** Removes only the demo data from the database. Other user data is unaffected.

**What Gets Deleted:**
- All 6 demo users (both PROD and DEV environments)
- All assets owned by demo users
- All maintenance records for demo assets

**Success Response (200 OK):**

```json
{
  "message": "Demo data removed successfully",
  "removedUsers": [
    "user_33UeIDzYloCoZABaaCR1WPmV7MT",
    "user_33UeKv6eNbmLb2HClHd1PN51AZ5",
    "user_33UeOCZ7LGxjHJ8dkwnAIozslO0",
    "user_33fKj66bKWI3f60HIg0L1tuUvip",
    "user_33fKlsH9bgC5XJlaOLXcPrrqXQI",
    "user_33fKntiTjEiZ1S9jXSmTwmqhlAc"
  ]
}
```

---

#### `GET /api/admin/seed/status`

**Description:** Checks if demo data currently exists in the database and returns a summary.

**Success Response (200 OK):**

```json
{
  "hasDemoData": true,
  "demoUserCount": 6,
  "demoUsers": [
    {
      "clerkId": "user_33UeIDzYloCoZABaaCR1WPmV7MT",
      "name": "John Smith",
      "email": "john.smith@demo.hippoexchange.com",
      "assetCount": 7
    },
    ...
  ]
}
```

---

## Additional Endpoints

#### `GET /join`

**Description:** A fun Easter egg endpoint that displays ASCII art welcoming users to "the bloat!"

**Authentication:** None required.

**Success Response (200 OK):** Plain text ASCII art.

---

## Configuration Notes

### Environment Variables

**Local Development:**
- `MONGO_CONNECTION_STRING`: `mongodb://devuser:devpass@mongodb:27017/?authSource=admin`
- `CLOUDINARY_URL`: Set in local environment or appsettings

**Production:**
- Secrets are fetched from Google Cloud Secret Manager
- Required secrets: `MONGO_CONNECTION_STRING`, `CLOUDINARY_URL`

### CORS

The API is configured with `AllowAll` CORS policy for development. This should be restricted in production.

---

**Last Updated:** October 11, 2025

**API Version:** v1