# Project Camp Backend

## 1. Project Overview

Project Camp Backend is a RESTful API service designed to support collaborative project management. It enables teams to create and manage projects, organize tasks and subtasks, manage team members, and maintain project-related notes.

The application implements secure authentication using JSON Web Tokens (JWT) and Role-Based Access Control (RBAC) to ensure secure access to resources based on user permissions.

## 2. Key Features

### User Authentication and Authorization
- User registration and login.
- JWT-based authentication.
- Access and refresh token management.
- Email verification.
- Forgot and reset password functionality.
- Change password functionality.
- Secure logout.
- Role-based access control.

### Project Management
- Create, view, update, and delete projects.
- Retrieve project details.
- View projects accessible to the logged-in user.
- Manage project members.

### Team Member Management
- Add members to projects through email.
- View project team members.
- Update member roles.
- Remove members from projects.

### Task Management
- Create, view, update, and delete tasks.
- Assign tasks to specific team members.
- Track task progress.
- Upload multiple file attachments.
- Manage task status using three states:
  - `todo`
  - `in_progress`
  - `done`

### Subtask Management
- Create subtasks under existing tasks.
- Update subtask details.
- Track subtask completion.
- Delete subtasks based on user permissions.

### Project Notes
- Create and manage project notes.
- View all project notes.
- Retrieve individual notes.
- Update and delete notes.

### System Health
- Health check endpoint for monitoring API availability.

## 3. Technology Stack

- **Runtime Environment:** Node.js
- **Backend Framework:** Express.js
- **Database:** MongoDB
- **ODM:** Mongoose
- **Authentication:** JSON Web Token (JWT)
- **Password Encryption:** bcrypt
- **File Uploads:** Multer
- **Email Services:** Nodemailer
- **Middleware:** Cookie Parser, CORS

## 4. User Roles and Permissions

The application implements three levels of user permissions.

| Feature | Admin | Project Admin | Member |
|---|---|---|---|
| Create Project | Yes | No | No |
| Update/Delete Project | Yes | No | No |
| Manage Project Members | Yes | No | No |
| Create/Update/Delete Tasks | Yes | Yes | No |
| View Tasks | Yes | Yes | Yes |
| Update Subtask Status | Yes | Yes | Yes |
| Create/Delete Subtasks | Yes | Yes | No |
| Create/Update/Delete Notes | Yes | No | No |
| View Project Notes | Yes | Yes | Yes |

## 5. API Endpoints

All endpoints are prefixed with:

`/api/v1`

### Authentication Routes

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Authenticate a user |
| POST | `/auth/logout` | Logout the current user |
| GET | `/auth/current-user` | Retrieve current user details |
| POST | `/auth/change-password` | Change password |
| POST | `/auth/refresh-token` | Refresh access token |
| GET | `/auth/verify-email/:verificationToken` | Verify email address |
| POST | `/auth/forgot-password` | Request password reset |
| POST | `/auth/reset-password/:resetToken` | Reset password |
| POST | `/auth/resend-email-verification` | Resend verification email |

### Project Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/projects/` | Retrieve user projects |
| POST | `/projects/` | Create a project |
| GET | `/projects/:projectId` | Retrieve project details |
| PUT | `/projects/:projectId` | Update a project |
| DELETE | `/projects/:projectId` | Delete a project |
| GET | `/projects/:projectId/members` | Retrieve project members |
| POST | `/projects/:projectId/members` | Add a project member |
| PUT | `/projects/:projectId/members/:userId` | Update member role |
| DELETE | `/projects/:projectId/members/:userId` | Remove a project member |

### Task and Subtask Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tasks/:projectId` | Retrieve project tasks |
| POST | `/tasks/:projectId` | Create a task |
| GET | `/tasks/:projectId/t/:taskId` | Retrieve task details |
| PUT | `/tasks/:projectId/t/:taskId` | Update a task |
| DELETE | `/tasks/:projectId/t/:taskId` | Delete a task |
| POST | `/tasks/:projectId/t/:taskId/subtasks` | Create a subtask |
| PUT | `/tasks/:projectId/st/:subTaskId` | Update a subtask |
| DELETE | `/tasks/:projectId/st/:subTaskId` | Delete a subtask |

### Project Notes Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/notes/:projectId` | Retrieve project notes |
| POST | `/notes/:projectId` | Create a note |
| GET | `/notes/:projectId/n/:noteId` | Retrieve note details |
| PUT | `/notes/:projectId/n/:noteId` | Update a note |
| DELETE | `/notes/:projectId/n/:noteId` | Delete a note |

### Health Check Route

| Method | Endpoint | Description |
|---|---|---|
| GET | `/healthcheck/` | Check API health status |

## 6. Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB
- Git

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd Project-Camp-Backend
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory and configure the required environment variables.

```env
PORT=8000
MONGODB_URI=your_mongodb_connection_string
CORS_ORIGIN=*
ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d
```

Configure any additional variables required for email services and other application functionality.

Do not commit your `.env` file or expose sensitive credentials.

### Step 5: Run the Application

```bash
npm run dev
```

The server will run at:

`http://localhost:8000`

The port and development command should match your actual project configuration.

## 7. Security Implementation

- JWT-based authentication.
- Role-based authorization middleware.
- Password hashing using bcrypt.
- Input validation.
- Email verification.
- Secure password reset functionality.
- File upload handling using Multer.
- CORS configuration.

## 8. Future Enhancements

- Real-time task updates and notifications.
- Task deadlines and priority management.
- Advanced project analytics.
- Enhanced team collaboration.
- API documentation using Swagger/OpenAPI.

## 9. Author

**Awi Kumari**

B.Tech, Electronics and Computer Science Engineering

GitHub: [Awikumari](https://github.com/Awikumari)

## 10. License

This project is intended for educational and development purposes. Licensing terms can be added as required.
