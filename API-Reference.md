# API Endpoints Reference

This page lists the primary REST API endpoints available in the backend.

## Authentication
* `POST /api/auth/login` - Authenticate and receive JWT token
* `POST /api/auth/register` - Register a new user
* `POST /api/auth/forgot-password` - Request a password reset link
* `POST /api/auth/reset-password` - Reset your password

## Projects & Tasks
* `GET /api/projects` - List all projects
* `POST /api/projects` - Create a new project
* `GET /api/projects/{id}` - Retrieve project details
* `PUT /api/projects/{id}` - Update a project
* `GET /api/tasks` - List all tasks
* `POST /api/tasks` - Create and assign a task
* `PUT /api/tasks/{id}` - Update task details

## Field Work (Progress & Issues)
* `GET /api/progress/project/{projectId}` - Get progress logs for a project
* `POST /api/progress` - Submit a new progress log (supports file attachments)
* `GET /api/issues` - List site issues
* `POST /api/issues` - Report a new site issue

## Documents & Approvals
* `POST /api/documents` - Upload a project document
* `GET /api/documents/{id}` - Download a document
* `GET /api/approvals` - List approval requests
* `POST /api/approvals` - Create an approval request for clients

## Administration
* `GET /api/admin/users` - List all users (Admin only)
* `POST /api/admin/users` - Create a user manually (Admin only)
* `GET /api/inquiries` - List public inquiries
