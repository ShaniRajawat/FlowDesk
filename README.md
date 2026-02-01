📌 Jira Clone – Requirements Document

Tech Stack: React.js + Spring Boot + PostgreSQL

1. Product Overview

Product Name: Jira Clone (Web Application)

Purpose:
A web-based project and issue tracking system that allows teams to plan, track, and manage software development work using projects, issues, boards, and sprints.

Scope:
This project is an MVP Jira-like system, focused on core agile workflows (Kanban + basic Scrum).

2. User Roles & Permissions
Roles

ADMIN

PROJECT_MANAGER

TEAM_MEMBER

VIEWER (optional)

Role Permissions
Feature	Admin	PM	Member	Viewer
Manage users	✅	❌	❌	❌
Create projects	✅	✅	❌	❌
Manage sprints	❌	✅	❌	❌
Create issues	✅	✅	✅	❌
Update issues	✅	✅	✅	❌
View issues	✅	✅	✅	✅
3. Functional Requirements
3.1 Authentication & Authorization
Features

User registration

User login

Logout

JWT-based authentication

Role-based authorization

Requirements

Passwords must be hashed (BCrypt)

JWT access token required for all protected APIs

Token expiration handling

3.2 User Management
Features

Create user (Admin only)

Assign roles

Activate / deactivate users

View user profile

User Fields

id

name

email

password

role

status (ACTIVE / INACTIVE)

createdAt

3.3 Project Management
Features

Create project

Edit project

Delete project

Add/remove users from project

View all projects assigned to user

Project Fields

id

name

key (unique, e.g. PROJ)

description

ownerId

createdAt

3.4 Issue Management (Core Feature)
Issue Types

BUG

TASK

STORY

EPIC (optional)

Issue Status
TO_DO → IN_PROGRESS → IN_REVIEW → DONE

Issue Priority

LOW

MEDIUM

HIGH

CRITICAL

Issue Fields

id

title

description

type

status

priority

assigneeId

reporterId

projectId

sprintId (nullable)

createdAt

updatedAt

Features

Create issue

Edit issue

Delete issue

Assign issue

Change status

Filter by status, assignee, priority

Search by title

3.5 Boards
Kanban Board

Issues grouped by status

Drag & drop between columns

Auto-update issue status on drag

Scrum Board

Backlog view

Active sprint view

Completed issues

3.6 Sprint Management
Sprint Fields

id

name

startDate

endDate

status (PLANNED / ACTIVE / COMPLETED)

projectId

Features

Create sprint

Start sprint

End sprint

Assign issues to sprint

View sprint progress

3.7 Comments & Activity Log
Comments

Add comment to issue

Edit/delete own comment

Activity Log

Status change history

Assignee changes

Sprint changes

3.8 Notifications (Phase 2)

Issue assigned

Comment added

Status changed

4. Non-Functional Requirements
Performance

Support 100–500 concurrent users

Security

JWT authentication

Password hashing

Role-based access control

Usability

Responsive UI

Clean Jira-like UX

Scalability

Modular backend

REST API architecture

5. System Architecture
[ React Frontend ]
       |
       | REST API (JSON)
       |
[ Spring Boot Backend ]
       |
       | JPA / Hibernate
       |
[ PostgreSQL Database ]

6. Backend Modules
auth-service
user-service
project-service
issue-service
sprint-service
comment-service
notification-service (future)

7. Database Schema (Tables)
users
id (PK)
name
email (unique)
password
role
status
created_at

projects
id (PK)
name
key (unique)
description
owner_id (FK -> users)
created_at

project_members
id (PK)
project_id (FK)
user_id (FK)

sprints
id (PK)
name
start_date
end_date
status
project_id (FK)

issues
id (PK)
title
description
type
status
priority
assignee_id (FK -> users)
reporter_id (FK -> users)
project_id (FK)
sprint_id (FK)
created_at
updated_at

comments
id (PK)
content
issue_id (FK)
user_id (FK)
created_at

issue_history
id (PK)
issue_id (FK)
field_changed
old_value
new_value
changed_by
changed_at

8. Frontend Pages
Public

Login

Register

Protected

Dashboard

Project List

Project Details

Kanban Board

Scrum Board

Sprint View

Issue Details

User Management (Admin)

9. MVP Delivery Plan
Phase 1 (MVP)

✅ Auth
✅ Projects
✅ Issues
✅ Kanban Board
✅ Basic Sprints
