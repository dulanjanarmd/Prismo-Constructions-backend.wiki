# Database Schema Overview

The backend uses a MySQL relational database managed via Hibernate/JPA.

## Core Entities

* **User**: Manages credentials, roles, and profile information.
* **Project**: Core entity representing a construction project.
* **Task**: A unit of work assigned to a User within a Project.
* **ProgressLog**: Daily or milestone progress reports with images.
* **SiteIssue**: Problems or blockers reported from the construction site.
* **Document**: Metadata and file paths for uploaded files.
* **ApprovalRequest**: Formal requests requiring client sign-off.

## Key Relationships

* **User → Projects**: One-to-Many
* **Project → Tasks**: One-to-Many
* **Project → ProgressLogs**: One-to-Many
* **Project → SiteIssues**: One-to-Many
* **Task → User**: Many-to-One
* **Project → Documents**: One-to-Many
