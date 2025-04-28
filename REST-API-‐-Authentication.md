# Authentication

## <mark>Registration (Sign Up)</mark>

### **Endpoint**
```http
POST /task-go/v1/auth/register
```

### **Request Body**
```json
{
  "username": "najat-mansour",
  "password": "Najat#Mansour28",
  "firstName": "Najat",
  "lastName": "Mansour",
  "email": "mansournajat7@gmail.com",
  "birthdate": "2003-01-28",
  "gender": "FEMALE",
  "address": {
    "country": "Palestine",
    "city": "Nablus",
    "town": "",
    "street": ""
  }
}
```

### **Possible Responses**

#### ✅ 201 Created
```json
{
  "message": "User registered successfully."
}
```

#### ⚠️ 400 Bad Request
```json
{
  "error": "Weak Password.",
}
```

#### ⚠️ 409 Conflict
```json
{
  "error": "Username or email already exists."
}
```
<hr/>

## <mark>Login</mark>

### **Endpoint**
```http
POST /task-go/v1/auth/login
```

### **Request Body**
```json
{
  "username": "najat-mansour",
  "password": "Najat@Mansour28"
}
```

### **Possible Responses**

#### ✅ 200 OK
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE3MDM3MjkzNzIsImV4cCI6MTcwMzczNjU3Mn0.oU3fsini19DS_BKpJ_4LZ3xENPiL4rMSrYCdJCQ1C04"
}
```

#### ⚠️ 400 Bad Request
```json
{
  "error": "Invalid username or password."
}

```
<hr/>

## <mark>Email Verification</mark>

### **Endpoint**
```http
POST /task-go/v1/auth/email-verification
```

### **Request Body**
```json
{
  "email": "mansournajat7@gmail.com"
}
```

### **Possible Responses**

#### ✅ 200 OK
```json
{
  "message": "Verification code sent successfully.",
  "code": "1234"
}
```

#### ⚠️ 400 Bad Request
```json
{
  "error": "Email address not found."
}
```