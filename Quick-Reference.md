# HippoExchange API - Quick Validation Reference

## 🎯 Required Fields Cheat Sheet

### Creating Resources

| Endpoint | Required Fields | Notes |
|----------|----------------|-------|
| `POST /assets` | • `itemName` | Only 1 required field! |
| `POST /assets/{assetId}/maintenance` | • `assetId` (URL only) | All body fields optional |
| `POST /assets/upload-image` | • `file` | Multipart form data |
| `PATCH /users/{userId}` | None | All fields optional |

### Updating Resources

| Endpoint | Required Fields | Notes |
|----------|----------------|-------|
| `PUT /assets/{assetId}` | • ALL 10 fields | Full replacement |
| `PUT /maintenance/{maintenanceId}` | • ALL 11 fields | Full replacement |

## 📋 Field Types Quick Reference

```javascript
// Asset Creation (minimal)
{
  "itemName": "Required String"
}

// Asset Update (all required)
{
  "itemName": "String",
  "brandName": "String",
  "category": "String", 
  "purchaseDate": "2023-07-03T00:00:00Z",  // ISO 8601
  "purchaseCost": 449.99,                   // decimal
  "currentLocation": "String",
  "images": ["https://..."],                // string array
  "conditionDescription": "String",
  "status": "available",                    // see status values
  "favorite": true                          // boolean
}

// Maintenance Creation (all optional)
{
  "brandName": "String",
  "productName": "String",
  "purchaseLocation": "String",
  "costPaid": 0.00,                        // decimal
  "maintenanceDueDate": "2026-04-01T00:00:00Z",
  "maintenanceTitle": "String",
  "maintenanceDescription": "String",
  "maintenanceStatus": "pending",          // see status values
  "preserveFromPrior": false,              // boolean
  "requiredTools": ["tool1", "tool2"],     // string array
  "toolLocation": "String"
}

// User Profile Update (all optional)
{
  "phoneNumber": "+1-555-0101",
  "address": {
    "street": "123 Main St",
    "city": "Springfield",
    "state": "IL",
    "postalCode": "62701",
    "country": "USA"
  }
}
```

## 🔐 Authentication

```javascript
// Most endpoints require this header:
{
  "X-User-Id": "user_33UeIDzYloCoZABaaCR1WPmV7MT"
}

// Exception: Image upload doesn't need auth
POST /assets/upload-image  // No X-User-Id needed
```

## ⚠️ Common Status Values

### Asset Status
- ✅ `"available"` - Ready to use/share
- 🔧 `"in_repair"` - Being fixed
- 🚫 `"unlisted"` - Not listed for sharing

### Maintenance Status
- ⏳ `"pending"` - Scheduled, not done
- ✅ `"completed"` - Finished
- 🔴 `"overdue"` - Past due date

## 🚨 Common Errors

| Code | Cause | Solution |
|------|-------|----------|
| 400 | Missing required field | Check required fields |
| 401 | Missing X-User-Id | Add auth header |
| 403 | Not your resource | Check ownership |
| 404 | Resource not found | Verify ID exists |
| 500 | Server error | Check logs |

## 💡 Pro Tips

### PUT vs PATCH
```
PUT  = Replace entire resource (all fields required)
PATCH = Update some fields (only on /users/{userId})
```

### Date Format
```
✅ "2023-07-03T00:00:00Z"    (ISO 8601 with Z)
❌ "07/03/2023"               (Wrong format)
❌ "2023-07-03"               (Missing time)
```

### Image Upload Workflow
```
1. POST /assets/upload-image (with file)
   → Returns: {"url": "https://..."}
   
2. Use URL in asset creation/update
   → "images": ["https://..."]
```

### Minimal Asset Creation
```json
{
  "itemName": "Lawn Mower"
}
// That's it! Everything else gets defaults
```

### Empty vs Missing Fields
```json
{
  "itemName": "Mower",
  "brandName": ""        // ✅ Empty string is valid
}

{
  "itemName": "Mower"
  // brandName missing    // ✅ Also valid (gets default "")
}
```

## 📊 Default Values

| Type | Default Value |
|------|---------------|
| string | `""` (empty string) |
| decimal | `0.00` |
| DateTime | `0001-01-01T00:00:00Z` |
| boolean | `false` |
| array | `[]` (empty array) |

## 🔗 Quick Endpoint Reference

```
# Assets
POST   /assets                            # Create (1 required field)
GET    /assets                            # List yours
GET    /assets/{id}                       # Get one
PUT    /assets/{id}                       # Update (all fields)
DELETE /assets/{id}                       # Delete

# Maintenance
POST   /assets/{assetId}/maintenance      # Create (0 required in body)
GET    /maintenance                       # List all yours
GET    /assets/{assetId}/maintenance      # List for asset
GET    /maintenance/{id}                  # Get one
PUT    /maintenance/{id}                  # Update (all fields)
DELETE /maintenance/{id}                  # Delete

# Users
GET    /users                             # List all
GET    /users/{userId}                    # Get one
PATCH  /users/{userId}                    # Update (partial)

# Utilities
POST   /assets/upload-image               # Upload image (no auth)
```

## 🎓 Example: Complete Asset Creation Flow

```javascript
// 1. Upload image
const formData = new FormData();
formData.append('file', imageFile);

const uploadResponse = await fetch('/assets/upload-image', {
  method: 'POST',
  body: formData
});

const { url } = await uploadResponse.json();

// 2. Create asset with minimal data
const assetResponse = await fetch('/assets', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-User-Id': 'user_33UeIDzYloCoZABaaCR1WPmV7MT'
  },
  body: JSON.stringify({
    itemName: 'Push Lawn Mower',
    images: [url]
    // Everything else is optional!
  })
});

// 3. Create maintenance for the asset
const asset = await assetResponse.json();

await fetch(`/assets/${asset.id}/maintenance`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-User-Id': 'user_33UeIDzYloCoZABaaCR1WPmV7MT'
  },
  body: JSON.stringify({
    maintenanceTitle: 'Oil Change',
    maintenanceDueDate: '2026-04-01T00:00:00Z'
    // All other fields optional!
  })
});
```