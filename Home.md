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
Local Development | http://localhost:8080
Production | https://api.thehippoexchange.com


<p><strong>Success Response (204 No Content):</strong> Indicates the deletion was successful.</p>
<p><strong>Error Responses:</strong></p>
<ul>
<li><strong>401 Unauthorized:</strong> Missing <code>X-User-Id</code> header</li>
<li><strong>403 Forbidden:</strong> User does not own the asset associated with this maintenance record</li>
<li><strong>404 Not Found:</strong> Maintenance record not found</li>
</ul>
<hr>
<h2>Clerk Webhooks (For Backend Developers)</h2>
<h4><code>POST /api/webhooks/clerk</code></h4>
<p><strong>Description:</strong> Receives webhook events from Clerk to create, update, or delete users in the application database, keeping them in sync.</p>
<p><strong>Authentication:</strong> Secured by Clerk's webhook signature (handled by Clerk).</p>
<p><strong>Event Types Handled:</strong> <code>user.created</code>, <code>user.updated</code>, <code>user.deleted</code>.</p>
<p><strong>Request Body Example:</strong></p>
<pre><code class="language-json">{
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
</code></pre>
<hr>
<h2>Admin &amp; Seeding (For Development)</h2>
<p>These endpoints are for setting up a local development environment with realistic test data.</p>
<h4><code>POST /api/admin/seed</code></h4>
<p><strong>Description:</strong> Seeds the database with demo users and their associated assets and maintenance records. This operation is idempotent; it clears old demo data before adding new data.</p>
<p><strong>What Gets Created:</strong></p>
<ul>
<li><strong>6 demo users</strong> (3 for Production Clerk environment + 3 for Development Clerk environment)</li>
<li><strong>5-10 assets per user</strong> (customized to each user's persona)</li>
<li><strong>8-15 maintenance records per asset</strong> (with varied statuses: overdue, pending, completed)</li>
</ul>
<p><strong>User Personas:</strong></p>
<ol>
<li><strong>John Smith</strong> - Homeowner with lawn/garden equipment</li>
<li><strong>Jane Doe</strong> - Hobbyist with workshop tools</li>
<li><strong>Bob Builder</strong> - Contractor with professional equipment</li>
</ol>
<p><strong>Success Response (200 OK):</strong></p>
<pre><code class="language-json">{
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
</code></pre>
<p><strong>Command Line Alternative:</strong></p>
<p>You can also seed the database using the command line:</p>
<pre><code class="language-bash">dotnet run --project src/HippoExchange.Api seed
</code></pre>
<hr>
<h4><code>DELETE /api/admin/seed</code></h4>
<p><strong>Description:</strong> Removes only the demo data from the database. Other user data is unaffected.</p>
<p><strong>What Gets Deleted:</strong></p>
<ul>
<li>All 6 demo users (both PROD and DEV environments)</li>
<li>All assets owned by demo users</li>
<li>All maintenance records for demo assets</li>
</ul>
<p><strong>Success Response (200 OK):</strong></p>
<pre><code class="language-json">{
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
</code></pre>
<hr>
<h4><code>GET /api/admin/seed/status</code></h4>
<p><strong>Description:</strong> Checks if demo data currently exists in the database and returns a summary.</p>
<p><strong>Success Response (200 OK):</strong></p>
<pre><code class="language-json">{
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
</code></pre>
<hr>
<h2>Additional Endpoints</h2>
<h4><code>GET /join</code></h4>
<p><strong>Description:</strong> A fun Easter egg endpoint that displays ASCII art welcoming users to "the bloat!"</p>
<p><strong>Authentication:</strong> None required.</p>
<p><strong>Success Response (200 OK):</strong> Plain text ASCII art.</p>
<hr>
<h2>Configuration Notes</h2>
<h3>Environment Variables</h3>
<p><strong>Local Development:</strong></p>
<ul>
<li><code>MONGO_CONNECTION_STRING</code>: <code>mongodb://devuser:devpass@mongodb:27017/?authSource=admin</code></li>
<li><code>CLOUDINARY_URL</code>: Set in local environment or appsettings</li>
</ul>
<p><strong>Production:</strong></p>
<ul>
<li>Secrets are fetched from Google Cloud Secret Manager</li>
<li>Required secrets: <code>MONGO_CONNECTION_STRING</code>, <code>CLOUDINARY_URL</code></li>
</ul>
<h3>CORS</h3>
<p>The API is configured with <code>AllowAll</code> CORS policy for development. This should be restricted in production.</p>
<hr>
<p><strong>Last Updated:</strong> October 11, 2025</p>
<p><strong>API Version:</strong> v1</p>
<p><strong>Support:</strong> For questions about this API, contact the web team or refer to the Swagger documentation at <code>/swagger</code>.</p></body></html><!--EndFragment-->
</body>
</html>