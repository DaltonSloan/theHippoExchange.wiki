## Overview

This document summarizes the data validation requirements added to the API documentation.

## Validation by Endpoint

### Assets

#### POST /assets
**Required Fields:**
- ✅ `itemName` (string) - ONLY required field

**Optional Fields with Defaults:**
- `brandName` → `""` (empty string)
- `category` → `""` 
- `purchaseDate` → `0001-01-01T00:00:00Z`
- `purchaseCost` → `0.00`
- `currentLocation` → `""`
- `images` → `[]` (empty array)
- `conditionDescription` → `""`
- `status` → `""`
- `favorite` → `false`

#### PUT /assets/{assetId}
**All Fields Required** (full replacement update):
- ✅ `itemName`
- ✅ `brandName`
- ✅ `category`
- ✅ `purchaseDate`
- ✅ `purchaseCost`
- ✅ `currentLocation`
- ✅ `images`
- ✅ `conditionDescription`
- ✅ `status`
- ✅ `favorite`

### Maintenance

#### POST /assets/{assetId}/maintenance
**Required Parameters:**
- ✅ `assetId` (from URL path, not body)

**All Body Fields Optional with Defaults:**
- `brandName` → `""`
- `productName` → `""`
- `purchaseLocation` → `""`
- `costPaid` → `0.00`
- `maintenanceDueDate` → `0001-01-01T00:00:00Z`
- `maintenanceTitle` → `""`
- `maintenanceDescription` → `""`
- `maintenanceStatus` → `"Pending"`
- `preserveFromPrior` → `false`
- `requiredTools` → `[]`
- `toolLocation` → `""`

#### PUT /maintenance/{maintenanceId}
**All Fields Required** (full replacement update):
- ✅ `brandName`
- ✅ `productName`
- ✅ `purchaseLocation`
- ✅ `costPaid`
- ✅ `maintenanceDueDate`
- ✅ `maintenanceTitle`
- ✅ `maintenanceDescription`
- ✅ `maintenanceStatus`
- ✅ `preserveFromPrior`
- ✅ `requiredTools`
- ✅ `toolLocation`

### Users

#### PATCH /users/{userId}
**All Fields Optional** (partial update):
- `phoneNumber` (string, nullable)
- `address` (object, nullable)
  - `address.street` (string, nullable)
  - `address.city` (string, nullable)
  - `address.state` (string, nullable)
  - `address.postalCode` (string, nullable)
  - `address.country` (string, nullable)

### Image Upload

#### POST /assets/upload-image
**Required:**
- ✅ `file` (multipart form file)

**Supported Formats:**
- Common image formats: .jpg, .jpeg, .png, .gif, .webp

## Data Type Reference

| Type | Example | Notes |
|------|---------|-------|
| `string` | `"Push Lawn Mower"` | Empty strings (`""`) are valid |
| `decimal` | `449.99` | For currency values |
| `DateTime` | `"2023-07-03T00:00:00Z"` | ISO 8601 format, UTC recommended |
| `boolean` | `true` or `false` | Lowercase in JSON |
| `string[]` | `["tool1", "tool2"]` | Array of strings |

## Common Validation Patterns

### Status Values

**Asset Status:**
- `"available"` - Asset is available for use/loan
- `"in_repair"` - Asset is being repaired
- `"unlisted"` - Asset is not listed for sharing

**Maintenance Status:**
- `"pending"` - Maintenance is scheduled but not complete
- `"completed"` - Maintenance has been completed
- `"overdue"` - Maintenance is past due date

### Date Format
All dates must use ISO 8601 format:
```
2023-07-03T00:00:00Z
```

### Image URLs
- Must be valid HTTP/HTTPS URLs
- Typically hosted on Cloudinary after upload
- Example: `https://res.cloudinary.com/dvnhbhrq2/image/upload/v1759632735/dv6hjmskjxp74tuxbxbf.png`

## Important Notes

### PUT vs PATCH
- **PUT**: Requires ALL fields (replaces entire resource)
- **PATCH**: Allows partial updates (only User profile endpoint)

### Authentication
- Most endpoints require `X-User-Id` header
- Image upload does NOT require authentication
- Missing authentication returns `401 Unauthorized`

### Ownership Validation
- Users can only access/modify their own resources
- Attempting to access another user's resource returns `403 Forbidden`
- System validates ownership on all asset and maintenance operations

## Error Responses

### 400 Bad Request
Returned when:
- Required fields are missing
- Invalid data types provided
- File upload fails (no file provided)

### 401 Unauthorized
Returned when:
- `X-User-Id` header is missing on protected endpoints
- `X-User-Id` doesn't match the requested userId

### 403 Forbidden
Returned when:
- User doesn't own the asset they're trying to access
- User doesn't own the asset associated with maintenance record

### 404 Not Found
Returned when:
- Requested resource doesn't exist
- User not found

### 500 Internal Server Error
Returned when:
- Image upload to Cloudinary fails
- Database operations fail
- Unexpected server errors occur

## Code Implementation Notes

### Model Attributes
The validation is enforced through C# data annotations:

```csharp
[Required]  // Field is required
public string ItemName { get; set; } = string.Empty;
```

### Default Values
Most optional fields have default values in the models:
- Strings default to `""` (empty string)
- Numbers default to `0` or `0.00`
- Booleans default to `false`
- Collections default to empty arrays/lists

### DateTime Handling
- MongoDB stores DateTime values
- API accepts ISO 8601 format strings
- Default DateTime is `0001-01-01T00:00:00Z` if not provided




