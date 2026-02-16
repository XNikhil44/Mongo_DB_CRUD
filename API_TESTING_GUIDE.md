# API Testing Guide

## Quick Test Steps

### 1. Test Root Endpoint
```bash
GET http://localhost:5000/
```

Expected Response:
```json
{
  "message": "Welcome to CRUD API with MongoDB!",
  "endpoints": { ... }
}
```

---

### 2. Create a User (POST)

**Request:**
```bash
POST http://localhost:5000/api/users
Content-Type: application/json

{
  "name": "Alice Smith",
  "email": "alice@example.com",
  "password": "alice123",
  "age": 28
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "_id": "65f1234567890abcdef12345",
    "name": "Alice Smith",
    "email": "alice@example.com",
    "age": 28,
    "createdAt": "2024-02-16T10:30:00.000Z",
    "updatedAt": "2024-02-16T10:30:00.000Z"
  }
}
```

---

### 3. Get All Users (GET)

**Request:**
```bash
GET http://localhost:5000/api/users
```

**Expected Response:**
```json
{
  "success": true,
  "count": 1,
  "data": [
    {
      "_id": "65f1234567890abcdef12345",
      "name": "Alice Smith",
      "email": "alice@example.com",
      "age": 28,
      "createdAt": "2024-02-16T10:30:00.000Z",
      "updatedAt": "2024-02-16T10:30:00.000Z"
    }
  ]
}
```

---

### 4. Get Single User (GET)

**Request:**
```bash
GET http://localhost:5000/api/users/65f1234567890abcdef12345
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "_id": "65f1234567890abcdef12345",
    "name": "Alice Smith",
    "email": "alice@example.com",
    "age": 28,
    "createdAt": "2024-02-16T10:30:00.000Z",
    "updatedAt": "2024-02-16T10:30:00.000Z"
  }
}
```

---

### 5. Update User (PUT)

**Request:**
```bash
PUT http://localhost:5000/api/users/65f1234567890abcdef12345
Content-Type: application/json

{
  "name": "Alice Johnson",
  "age": 29
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "User updated successfully",
  "data": {
    "_id": "65f1234567890abcdef12345",
    "name": "Alice Johnson",
    "email": "alice@example.com",
    "age": 29,
    "createdAt": "2024-02-16T10:30:00.000Z",
    "updatedAt": "2024-02-16T10:35:00.000Z"
  }
}
```

---

### 6. Delete User (DELETE)

**Request:**
```bash
DELETE http://localhost:5000/api/users/65f1234567890abcdef12345
```

**Expected Response:**
```json
{
  "success": true,
  "message": "User deleted successfully",
  "data": {
    "_id": "65f1234567890abcdef12345",
    "name": "Alice Johnson",
    "email": "alice@example.com",
    "age": 29
  }
}
```

---

## Testing with cURL Commands

### Create User
```bash
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Bob Wilson",
    "email": "bob@example.com",
    "password": "bob12345",
    "age": 32
  }'
```

### Get All Users
```bash
curl http://localhost:5000/api/users
```

### Get Single User (replace USER_ID)
```bash
curl http://localhost:5000/api/users/USER_ID
```

### Update User (replace USER_ID)
```bash
curl -X PUT http://localhost:5000/api/users/USER_ID \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Bob Williams",
    "age": 33
  }'
```

### Delete User (replace USER_ID)
```bash
curl -X DELETE http://localhost:5000/api/users/USER_ID
```

---

## Error Cases to Test

### 1. Duplicate Email
Try creating two users with same email - should get error.

### 2. Invalid Email Format
```json
{
  "name": "Test",
  "email": "notanemail",
  "password": "test123"
}
```

### 3. Missing Required Fields
```json
{
  "name": "Test"
}
```

### 4. User Not Found
Get/Update/Delete with invalid ID - should return 404.

### 5. Invalid User ID Format
Use malformed ID - should return error.

---

## Postman Collection

You can import this into Postman:

1. Open Postman
2. Click Import
3. Create new requests for each endpoint above
4. Save as collection "MongoDB CRUD API"

---

## Test Checklist

- [ ] GET / returns welcome message
- [ ] POST /api/users creates new user
- [ ] POST /api/users rejects duplicate email
- [ ] POST /api/users validates email format
- [ ] POST /api/users validates required fields
- [ ] GET /api/users returns all users
- [ ] GET /api/users/:id returns single user
- [ ] GET /api/users/:id returns 404 for invalid ID
- [ ] PUT /api/users/:id updates user
- [ ] PUT /api/users/:id returns 404 for invalid ID
- [ ] DELETE /api/users/:id deletes user
- [ ] DELETE /api/users/:id returns 404 for invalid ID
- [ ] Passwords are hidden in responses

---

## Notes

- Replace `localhost:5000` with your Render URL when testing deployed version
- Save the `_id` from create response to use in update/delete tests
- Password field is never returned in GET responses (security feature)
