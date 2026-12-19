
# University IT Help Desk System

## Project Overview

The University IT Help Desk System is a Java-based application designed to streamline technical support requests within a university environment. Students can submit and track IT support tickets, while IT technicians can review, manage, and update ticket statuses.

The system demonstrates practical IT support workflows, user authentication, role-based access control, database integration, and software development.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Java | Application development |
| Java Swing | Graphical user interface |
| SQLite | Database management |
| Maven | Build and dependency management |
| Git | Version control |
| GitHub | Repository management |

## Key Features

### User Authentication
- Student and IT technician login.
- Credential validation.
- Role-based access control.

### Student Interface
- Submit technical support tickets.
- Specify ticket titles, descriptions, categories, and priorities.
- View previously submitted tickets.
- Track ticket statuses.

### IT Technician Interface
- View submitted support requests.
- Review ticket information.
- Manage support tickets.
- Update ticket statuses.

### Database Management
- SQLite database integration.
- Persistent ticket storage.
- Ticket retrieval and status updates.

## System Architecture

The application follows a layered architecture consisting of three primary components:

- **User Interface Layer:** Provides graphical interfaces for students and IT technicians using Java Swing.
- **Functional Layer:** Handles authentication, application logic, and ticket management.
- **Middleware and Data Layer:** Manages database connectivity, data retrieval, and persistent storage using SQLite.

```mermaid
flowchart TD
    A[Student] --> C[User Interface]
    B[IT Technician] --> C
    C --> D[Authentication Service]
    C --> E[Ticket Service]
    E --> F[Middleware and Data Layer]
    F --> G[(SQLite Database)]
```

## User Workflow

### Student Workflow

1. Log in using student credentials.
2. Access the student dashboard.
3. Submit a technical support ticket.
4. View submitted tickets.
5. Monitor ticket status.

### Technician Workflow

1. Log in using technician credentials.
2. Access the technician dashboard.
3. Review submitted support tickets.
4. Update ticket statuses.

## Functional Testing

| Test Case | Expected Result |
|-----------|-----------------|
| User authentication | User accesses the appropriate interface |
| Ticket submission | Support ticket is successfully created |
| Ticket retrieval | Previously submitted tickets are displayed |
| Technician access | Technician can review support requests |
| Status update | Ticket status is successfully updated |
| Data persistence | Ticket records remain available after logging out |

## Skills Demonstrated

- IT support and ticket management
- Technical troubleshooting
- User authentication
- Role-based access control (RBAC)
- Database integration
- Object-oriented programming
- Functional testing
- Software architecture
- Git version control


## Application Screenshots


#### Login Screen
Provides a centralized login interface for students and IT technicians. Users are directed to their respective dashboards based on their assigned roles.

![Login Screen](screenshots/login-screen.png)

### Student Interface

#### Student Dashboard
Allows students to create support tickets, view existing requests, and log out of the application.

![Student Dashboard](screenshots/student-dashboard.png)

#### Create Support Ticket
Students can submit technical support requests by providing a ticket title, category, priority, and description.

![Create Ticket](screenshots/create-ticket.png)

#### View Support Tickets
Students can view their submitted tickets and track their current statuses, including Open, In Progress, and Resolved.

![Student Tickets](screenshots/student-tickets.png)

### IT Technician Interface

#### Technician Dashboard
Provides IT technicians with access to the ticket management interface.

![Technician Dashboard](screenshots/technician-dashboard.png)

#### Manage Student Tickets
Technicians can review submitted support tickets, identify ticket priorities and categories, and update ticket statuses throughout the support process.

![Manage Tickets](screenshots/manage-tickets.png)

