# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Teacher authentication
- Sign up for activities as an authenticated teacher
- Remove participants as an authenticated teacher

## Teacher Login

Teacher credentials are read from `teachers.json`. The sample credentials are:

- Username: `admin`
- Password: `admin`

Change these credentials before using the application outside a local exercise environment.

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Run the application:

   ```
   python app.py
   ```

3. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                                                         |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities with their details and current participant count |
| POST   | `/admin/login?username=admin&password=admin`                     | Create an admin session token                                      |
| POST   | `/admin/logout`                                                   | End an admin session                                               |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Sign up for an activity (admin token required)                     |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Remove a participant (admin token required)                 |

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
