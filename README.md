# TaskSphere

### Smart Team Collaboration and Project Management System

![Status](https://img.shields.io/badge/Status-Under%20Development-orange)
![Frontend](https://img.shields.io/badge/Frontend-HTML%20CSS%20JS-blue)
![Backend](https://img.shields.io/badge/Backend-Java%20Servlets-red)
![Database](https://img.shields.io/badge/Database-MySQL-blue)
![Server](https://img.shields.io/badge/Server-Tomcat%2011-yellow)

## Project Overview

TaskSphere is a web-based team collaboration and project management
system designed to simplify project planning, task allocation,
deadline management, and progress tracking.

The platform aims to provide a centralized workspace where users
can create projects, assign tasks, collaborate with team members,
and monitor project progress efficiently.

This project is being developed as part of the Advanced Server-Side
Programming (ASP) course.

## Problem Statement

Managing projects and coordinating team members manually can lead
to missed deadlines, communication gaps, improper task allocation,
and difficulties in tracking project progress.

TaskSphere aims to overcome these challenges by providing an
organized and centralized project management platform.

## Project Objectives

- Simplify project creation and management.
- Enable efficient task allocation among team members.
- Monitor deadlines and task completion.
- Improve team collaboration and communication.
- Provide centralized project progress tracking.
- Implement server-side programming and database connectivity.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, Bootstrap |
| Backend | Java Servlets, JSP |
| Application Server | Apache Tomcat 11 |
| Database | MySQL |
| Development Environment | XAMPP |
| Version Control | Git and GitHub |

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[Web Browser]
    B --> C[HTML, CSS, JavaScript, Bootstrap]
    C <--> D[Apache Tomcat 11]
    subgraph Application Layer
        D <--> E[Java Servlets]
        E <--> F[JSP]
        E <--> G[Business Logic]
    end
    G <--> H[JDBC]
    H <--> I[(MySQL Database)]
```

## Proposed Features

- User Registration and Authentication
- User Dashboard
- Project Creation and Management
- Team Member Management
- Task Creation and Assignment
- Deadline Management
- Task Status Updates
- Project Progress Tracking
- Team Collaboration
- Database Integration

## Project Modules

| Module | Description |
|---|---|
| Authentication | User registration and login |
| Dashboard | Overview of projects and tasks |
| Project Management | Create and manage projects |
| Team Management | Manage project team members |
| Task Management | Create, assign and update tasks |
| Deadline Management | Monitor task deadlines |
| Progress Tracking | Track overall project completion |

## Repository Structure

    TaskSphere/
    ├── ASPLab1/
    │   ├── index.html
    │   └── login.html
    └── README.md

The repository structure will be expanded as additional
modules are implemented.

## Weekly Development Progress

| Week | Implementation | Status |
|---|---|---|
| Week 1 | Landing page and login page | Completed |
| Week 2 | Upcoming implementation | Pending |
| Week 3 | Upcoming implementation | Pending |
| Week 4 | Upcoming implementation | Pending |

This section will be updated weekly to reflect the actual
development progress.

## How to Run the Current Version

1. Download or clone this repository.
2. Place the ASPLab1 folder inside the XAMPP htdocs directory.
3. Open the XAMPP Control Panel.
4. Start the Apache server.
5. Open a browser and navigate to:

       http://localhost/ASPLab1/index.html

The current version contains frontend pages. Apache Tomcat
and MySQL will be configured during backend development.

## Expected Outcome

A functional web application that enables users to manage
projects, assign tasks, collaborate with team members,
monitor deadlines, and track project progress through
a centralized platform.

## Academic Information

- University: VIT-AP University
- Course: Advanced Server-Side Programming
- Project Title: TaskSphere
- Project Status: Under Development

---

Developed as an academic project with continuous weekly
implementation, documentation, and version control.
