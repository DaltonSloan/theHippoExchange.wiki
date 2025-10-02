<html><head></head><body><h1>HippoExchange Backend Wiki</h1>
<p>REST API for cataloging personal assets and scheduling preventative maintenance.</p>
<p><strong>Core Features:</strong> Asset management, maintenance tracking, user profiles, Clerk authentication</p>
<hr>
<h2>🚀 Quick Start</h2>
<h3>Frontend Developers</h3>
<ol>
<li><strong>[[Quick Start Guide]]</strong> - First API call in 5 minutes</li>
<li><strong>[[Authentication Setup]]</strong> - Clerk integration</li>
<li><strong>[[Common Workflows]]</strong> - API sequences for typical features</li>
</ol>
<h3>Backend Developers</h3>
<ol>
<li><strong>[[Local Development Setup]]</strong> - Environment setup</li>
<li><strong>[[Database Schema]]</strong> - MongoDB structure</li>
<li><strong>[[Deployment Guide]]</strong> - Production deployment</li>
</ol>
<hr>
<h2>📚 API Endpoints</h2>
<h3><strong>[[Assets API]]</strong></h3>
<p>Asset catalog management - create, retrieve, update, and delete assets.</p>
<p><strong>Endpoints:</strong> <code>POST /api/assets</code>, <code>GET /api/assets</code>, <code>PUT /api/assets/{id}</code>, <code>GET /api/users/{userId}/assets</code></p>
<hr>
<h3><strong>[[Maintenance API]]</strong></h3>
<p>Maintenance scheduling and tracking for assets.</p>
<p><strong>Endpoints:</strong> <code>POST /api/assets/{id}/maintenance</code>, <code>GET /api/assets/{id}/maintenance</code>, <code>GET /api/maintenace</code></p>
<p>⚠️ <strong>Note:</strong> Global endpoint typo: <code>/api/maintenace</code> (missing 'n')</p>
<hr>
<h3><strong>[[User Management]]</strong></h3>
<p>User profiles and Clerk authentication integration.</p>
<p><strong>Endpoints:</strong> <code>GET /users/{id}</code>, <code>PATCH /users/{id}</code>, <code>POST /api/webhooks/clerk</code>, <code>GET /users</code></p>
<hr>
<h3><strong>[[Admin &amp; Database]]</strong></h3>
<p>Database seeding and development tools.</p>
<p><strong>Endpoints:</strong> <code>POST /api/admin/seed</code>, <code>DELETE /api/admin/seed</code>, <code>GET /api/admin/seed/status</code></p>
<p><strong>Demo Users:</strong></p>
<ul>
<li><code>user_33UeIDzYloCoZABaaCR1WPmV7MT</code> (John Smith - Homeowner)</li>
<li><code>user_33UeKv6eNbmLb2HClHd1PN51AZ5</code> (Jane Doe - Hobbyist)</li>
<li><code>user_33UeOCZ7LGxjHJ8dkwnAIozslO0</code> (Bob Builder - Contractor)</li>
</ul>
<hr>
<h2>🎯 Common Use Cases</h2>
<p><strong>Frontend Implementation:</strong></p>
<ul>
<li><strong>[[Display Asset Inventory]]</strong> - Dashboard with all user assets</li>
<li><strong>[[Create Asset with Maintenance]]</strong> - Multi-step form workflow</li>
<li><strong>[[Show Upcoming Maintenance]]</strong> - Calendar/list views with filters</li>
<li><strong>[[Search and Filter Assets]]</strong> - Client-side filtering patterns</li>
</ul>
<p><strong>Mobile Development:</strong></p>
<ul>
<li><strong>[[Mobile Authentication]]</strong> - Clerk mobile integration</li>
<li><strong>[[Offline Sync]]</strong> - Offline-first strategies</li>
<li><strong>[[Image Upload]]</strong> - Asset photo handling</li>
</ul>
<hr>
<h2>🛠️ Developer Resources</h2>
<p><strong>Reference:</strong></p>
<ul>
<li><strong>[[Data Models]]</strong> - Complete field reference for all entities</li>
<li><strong>[[API Response Formats]]</strong> - Success and error structures</li>
<li><strong>[[Status Codes]]</strong> - HTTP codes in context</li>
<li><strong>[[Date &amp; Time Handling]]</strong> - UTC conventions</li>
</ul>
<p><strong>Integration:</strong></p>
<ul>
<li><strong>[[Clerk Webhooks]]</strong> - User lifecycle events</li>
<li><strong>[[File Upload]]</strong> - Asset image storage</li>
<li><strong>[[Error Handling]]</strong> - Error response patterns</li>
</ul>
<p><strong>Testing:</strong></p>
<ul>
<li><strong>[[Demo Data]]</strong> - Pre-seeded test data</li>
<li><strong>[[Postman Collections]]</strong> - API test imports</li>
<li><strong>[[Troubleshooting]]</strong> - Common issues and solutions</li>
</ul>
<hr>
<h2>🔗 Essential Links</h2>

Resource | URL
-- | --
Production API | https://api.thehippoexchange.com/swagger
Local Swagger | http://localhost:8080/swagger
Mongo Express | http://localhost:8081 (admin/admin)
GitHub | https://github.com/DaltonSloan/theHippoExchange


<hr>
<h2>📋 Tech Stack</h2>
<p>.NET 8 • C# • MongoDB 7 • Clerk Auth • Docker • Google Cloud Run • Swagger/OpenAPI</p>
<hr>
<h2>🔍 Quick Navigation</h2>
<p><strong>Building frontend?</strong> → Start with [[Quick Start Guide]] and [[Assets API]]<br>
<strong>Backend development?</strong> → Check [[Local Development Setup]]<br>
<strong>Testing/QA?</strong> → See [[Demo Data]] and [[Troubleshooting]]</p>
<p><strong>Need help with:</strong></p>
<ul>
<li>Authentication → [[Authentication Setup]]</li>
<li>Errors → [[Error Handling]]</li>
<li>Database → [[Database Schema]]</li>
<li>Deployment → [[Deployment Guide]]</li>
</ul>
<hr>
<h2>🆘 Support</h2>
<ol>
<li>Search this wiki</li>
<li>Check [[Troubleshooting]]</li>
<li>Ask in Discord #database (Web Team)</li>
<li>File GitHub issue</li>
</ol>
<hr>
<p><em>Last updated: October 2, 2025</em></p></body></html>