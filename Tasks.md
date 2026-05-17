# Tasks

The **Tasks** module provides a lightweight to-do and activity tracker for the admin team. Tasks can be assigned to team members, linked to contacts or projects, and tracked through a status workflow.

## Creating a Task

| Field | Notes |
|-------|-------|
| Title | Required |
| Description | Optional free text |
| Priority | Low / Normal / High / Urgent |
| Due date | Optional |
| Assignee | Any admin user |
| Contact | Optional link to a contact record |
| Project | Optional link to a project |

## Status Workflow

```
Open  →  In Progress  →  Completed
```

Status changes are recorded in the activity log with timestamp and user.

## Task List

- Filter by **status**, **priority**, **assignee** or **due date**
- **My Tasks** toggle — show only tasks assigned to the current user
- Overdue tasks are highlighted

## Notifications

Assigned users receive an in-app notification when a task is assigned to them or when the due date approaches.

## Navigation

`Admin → Tasks`

## Related

- [Projects](Projects) — tasks can be linked to a project
- [Contacts](Contacts) — tasks can be linked to a contact
- [Audit Log](Audit-Log) — task status changes are logged
