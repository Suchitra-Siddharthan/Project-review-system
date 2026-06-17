# Project Review System

## Overview

The Project Review System is a web-based platform developed to streamline and automate the academic project evaluation process in educational institutions. The system manages project teams, guide allocation, review panel formation, review scheduling, attendance tracking, and evaluation workflows through a centralized interface.

This project was developed as part of an internship under the Department of Computer Science and Engineering (DCSE), College of Engineering Guindy (CEG), Anna University. The system is intended for institutional deployment to support project monitoring and evaluation activities at scale.

---

## Objectives

- Digitize the project review workflow.
- Eliminate manual project allocation and evaluation processes.
- Facilitate efficient guide and review panel management.
- Automate review scheduling and attendance tracking.
- Maintain centralized records of evaluations and marks.
- Improve transparency and accessibility for students and faculty.

---

## Key Features

### Authentication and Authorization

- Secure user authentication.
- JWT-based session management.
- Role-Based Access Control (RBAC).
- Protected routes and APIs.

### User Roles

The system supports multiple user roles:

- Administrator
- Student
- Guide
- Panel Member
- Coordinator

Each role has access only to the functionalities relevant to their responsibilities.

---

### Team Management

- Team creation and management.
- Team leader assignment.
- Member addition and removal.
- Team status tracking.

---

### Guide Selection and Allocation

- Students can request preferred guides.
- Guide request approval and rejection workflow.
- Guide mapping window configurable by administrators.
- Automated restriction of requests outside the configured time period.

---

### Review Panel Management

- Creation of review panels.
- Assignment of internal and external evaluators.
- Panel coordinator management.
- Panel member management.

---

### Team-to-Panel Mapping

- Administrative assignment of teams to review panels.
- Centralized management of review responsibilities.
- Flexible panel allocation workflow.

---

### Review Scheduling

- Review timetable creation.
- Review slot management.
- Multiple review phases support.
- Review schedule tracking.

Supported evaluation stages:

- Review 1
- Review 2
- Review 3
- Viva Voce

---

### Evaluation Management

- Review mark entry.
- Viva mark entry.
- Faculty evaluation workflow.
- Automatic score calculations.
- Historical review record maintenance.

---

### Attendance Management

- Student attendance tracking.
- Review-wise attendance records.
- Attendance approval workflow.
- Review participation verification.

---

### Dashboard and Monitoring

- Role-specific dashboards.
- Project progress monitoring.
- Evaluation tracking.
- Review status visibility.

---

## System Workflow

### Student Workflow

1. Register/Login.
2. Create project team.
3. Add team members.
4. Select preferred guide.
5. Submit guide requests.
6. View guide allocation status.
7. Attend scheduled reviews.
8. View marks and evaluation progress.

---

### Guide Workflow

1. Login to the system.
2. Review incoming guide requests.
3. Accept or reject requests.
4. Monitor assigned teams.
5. Track student progress.

---

### Administrator Workflow

1. Manage users and permissions.
2. Configure guide allocation windows.
3. Create review panels.
4. Assign panel members.
5. Map teams to panels.
6. Schedule reviews.
7. Monitor review activities.

---

### Panel Workflow

1. Access assigned teams.
2. Conduct evaluations.
3. Record marks.
4. Enter feedback.
5. Verify attendance.
6. Complete review assessments.

---

## Technology Stack

### Backend

- Java
- Spring Boot
- Spring Security
- JWT Authentication
- Maven

### Database

- MongoDB

### Frontend

- React.js
- JavaScript
- HTML5
- CSS3

### Additional Tools

- Git
- GitHub
- REST APIs

---

## Database Design

The system is centered around the following major entities:

- User
- Team
- Panel
- Team Panel Assignment
- Mark
- Attendance
- Timetable

These entities collectively support authentication, team management, guide allocation, review scheduling, attendance tracking, and evaluation workflows.

---

## Security Features

- JWT Authentication
- Password Encryption
- Protected APIs
- Role-Based Authorization
- Access Restriction Based on User Roles

---

## Future Enhancements

- Automated email notifications.
- Project proposal submission workflow.
- Analytics dashboard for administrators.
- Report generation and export.
- Faculty workload analysis.
- Cloud deployment and scaling.
- Mobile-friendly interface improvements.

---

## Deployment Status

The system is currently under active development and enhancement as part of the internship initiative.

Institutional deployment is planned following completion of testing, validation, and review phases.

---

## Learning Outcomes

This project provided hands-on experience with:

- Full Stack Application Development
- Spring Boot Development
- REST API Design
- MongoDB Database Design
- Authentication and Authorization
- Role-Based Access Control
- Academic Workflow Automation
- Software Architecture and Design
- Team Collaboration and Version Control

---

## Acknowledgements

This project was developed during an internship under the **Department of Computer Science and Engineering (DCSE), College of Engineering Guindy (CEG), Anna University**.

The project aims to support and modernize academic project review processes through a scalable and maintainable software solution.

---
