# API Documentation 🔌

This document outlines the available API endpoints in the Student Management System. The API is built using Django REST framework.

## Authentication

The API uses token-based authentication. All endpoints require authentication unless specified otherwise.

### Default Permission
```python
REST_FRAMEWORK = {
    "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.AllowAny"]
}
```

## Base URL

All API endpoints are prefixed with `/api/v1/`

## Endpoints

### Authentication

#### Login
- **URL**: `/login/`
- **Method**: `POST`
- **Auth Required**: No
- **Data**:
  ```json
  {
    "phone": "string",
    "password": "string"
  }
  ```
- **Success Response**: `200 OK`
  ```json
  {
    "token": "string",
    "user_type": "string",
    "user_id": "integer"
  }
  ```

### Students

#### List Students
- **URL**: `/students/`
- **Method**: `GET`
- **Auth Required**: Yes
- **Success Response**: `200 OK`
  ```json
  [
    {
      "id": "integer",
      "name": "string",
      "phone": "string",
      "email": "string",
      "course": {
        "id": "integer",
        "name": "string"
      },
      "current_semester": "integer",
      "status": "string"
    }
  ]
  ```

#### Student Detail
- **URL**: `/students/{id}/`
- **Method**: `GET`
- **Auth Required**: Yes
- **Success Response**: `200 OK`
  ```json
  {
    "id": "integer",
    "name": "string",
    "phone": "string",
    "email": "string",
    "course": {
      "id": "integer",
      "name": "string"
    },
    "current_semester": "integer",
    "status": "string",
    "gender": "string",
    "birth_date": "date",
    "address": "string"
  }
  ```

### Staff

#### List Staff
- **URL**: `/staff/`
- **Method**: `GET`
- **Auth Required**: Yes
- **Success Response**: `200 OK`
  ```json
  [
    {
      "id": "integer",
      "name": "string",
      "phone": "string",
      "email": "string",
      "designation": "string"
    }
  ]
  ```

#### Staff Detail
- **URL**: `/staff/{id}/`
- **Method**: `GET`
- **Auth Required**: Yes
- **Success Response**: `200 OK`
  ```json
  {
    "id": "integer",
    "name": "string",
    "phone": "string",
    "email": "string",
    "designation": "string",
    "gender": "string",
    "birth_date": "date",
    "address": "string"
  }
  ```

### Attendance

#### Mark Attendance
- **URL**: `/attendance/mark/`
- **Method**: `POST`
- **Auth Required**: Yes
- **Data**:
  ```json
  {
    "date": "date",
    "subject_id": "integer",
    "batch_id": "integer",
    "attendance_records": [
      {
        "student_id": "integer",
        "status": "boolean"
      }
    ]
  }
  ```
- **Success Response**: `201 Created`

#### Get Attendance
- **URL**: `/attendance/`
- **Method**: `GET`
- **Auth Required**: Yes
- **Query Parameters**:
  - `date`: Date (YYYY-MM-DD)
  - `subject_id`: Integer
  - `batch_id`: Integer
- **Success Response**: `200 OK`
  ```json
  {
    "date": "date",
    "subject": {
      "id": "integer",
      "name": "string"
    },
    "records": [
      {
        "student": {
          "id": "integer",
          "name": "string"
        },
        "status": "boolean"
      }
    ]
  }
  ```

### Leave Management

#### Request Leave (Student)
- **URL**: `/student/leave/`
- **Method**: `POST`
- **Auth Required**: Yes
- **Data**:
  ```json
  {
    "date": "date",
    "message": "string"
  }
  ```
- **Success Response**: `201 Created`

#### Request Leave (Staff)
- **URL**: `/staff/leave/`
- **Method**: `POST`
- **Auth Required**: Yes
- **Data**:
  ```json
  {
    "date": "date",
    "message": "string"
  }
  ```
- **Success Response**: `201 Created`

### Feedback

#### Submit Student Feedback
- **URL**: `/feedback/student/`
- **Method**: `POST`
- **Auth Required**: Yes
- **Data**:
  ```json
  {
    "subject_id": "integer",
    "feedback": "string",
    "rating": "integer"
  }
  ```
- **Success Response**: `201 Created`

#### Submit Institute Feedback
- **URL**: `/feedback/institute/`
- **Method**: `POST`
- **Auth Required**: Yes
- **Data**:
  ```json
  {
    "feedback": "string"
  }
  ```
- **Success Response**: `201 Created`

### Notifications

#### Register FCM Token
- **URL**: `/fcm/register/`
- **Method**: `POST`
- **Auth Required**: Yes
- **Data**:
  ```json
  {
    "token": "string"
  }
  ```
- **Success Response**: `201 Created`

## Error Responses

### Common Error Codes
- `400 Bad Request`: Invalid data provided
- `401 Unauthorized`: Authentication failed
- `403 Forbidden`: Permission denied
- `404 Not Found`: Resource not found
- `500 Internal Server Error`: Server error

### Error Response Format
```json
{
  "error": "string",
  "message": "string",
  "details": {}
}
```

## API Usage Examples

### Python (using requests)
```python
import requests

# Login
response = requests.post(
    "http://localhost:8000/api/v1/login/",
    json={"phone": "1234567890", "password": "password"}
)
token = response.json()["token"]

# Get students list
headers = {"Authorization": f"Token {token}"}
response = requests.get(
    "http://localhost:8000/api/v1/students/",
    headers=headers
)
students = response.json()
```

### JavaScript (using fetch)
```javascript
// Login
fetch("http://localhost:8000/api/v1/login/", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    phone: "1234567890",
    password: "password",
  }),
})
.then(response => response.json())
.then(data => {
  const token = data.token;
  
  // Get students list
  return fetch("http://localhost:8000/api/v1/students/", {
    headers: {
      "Authorization": `Token ${token}`,
    },
  });
})
.then(response => response.json())
.then(students => console.log(students));
```

## Best Practices

1. Always include authentication token in headers
2. Handle errors appropriately
3. Validate data before sending
4. Use appropriate HTTP methods
5. Follow rate limiting guidelines

## Rate Limiting

The API implements rate limiting to prevent abuse:
- Anonymous users: 100 requests per hour
- Authenticated users: 1000 requests per hour

## Additional Resources

- [Django REST Framework Documentation](https://www.django-rest-framework.org/)
- [API Testing Tools](https://www.postman.com/)
- [Authentication Guide](Authentication-Guide)

---

> **Note**: Keep your API tokens secure and never expose them in client-side code. 