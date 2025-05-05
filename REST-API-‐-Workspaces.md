# Workspaces

## <mark>Create Workspace</mark>

### **Endpoint**

```http
POST /task-go/v1/workspaces
```

### **Request Headers**

| Header        | Value          |
| ------------- | -------------- |
| Authorization | Bearer `<JWT>` |

### **Request Body**

```json
{
  "name": "My Workspace",
  "description": "This is my main project workspace."
}
```

### **Possible Responses**

#### ✅ 201 Created

```json
{
  "id": "9fc809a4-023f-4d94-87ee-574a62bc4a79",
  "name": "My Workspace",
  "description": "This is my main project workspace.",
  "userId": "d616abae-ab45-4d55-b996-7bc63f8f4c0c"
}
```

#### 🔐 401 Unauthorized

```json
{
  "error": "Unauthorized. Token missing or invalid."
}
```

#### ❌ 400 Bad Request

```json
{
  "error": "Workspace name is required."
}
```

---

## <mark>Update Workspace Info</mark>

### **Endpoint**

```http
PATCH /task-go/v1/workspaces/:workspaceId
```

### **Request Headers**

| Header        | Value          |
| ------------- | -------------- |
| Authorization | Bearer `<JWT>` |

### **Request Body**

```json
{
  "name": "Updated Workspace Name",
  "description": "Updated workspace description."
}
```
> All fields are optional.

### **Possible Responses**

#### ✅ 200 OK

```json
{
  "id": "9fc809a4-023f-4d94-87ee-574a62bc4a79",
  "name": "Updated Workspace Name",
  "description": "Updated workspace description."
}
```

#### 🔐 401 Unauthorized

```json
{
  "error": "Unauthorized. Token missing or invalid."
}
```

#### ❌ 404 Not Found

```json
{
  "error": "Workspace not found."
}
```

---

## <mark>Get All User Workspaces</mark>

### **Endpoint**

```http
GET /task-go/v1/workspaces
```

### **Request Headers**

| Header        | Value          |
| ------------- | -------------- |
| Authorization | Bearer `<JWT>` |

### **Possible Responses**

#### ✅ 200 OK

```json
[
  {
    "id": "9fc809a4-023f-4d94-87ee-574a62bc4a79",
    "name": "My Workspace",
    "description": "This is my main project workspace.",
    "members": [
      {
        "id": "d616abae-ab45-4d55-b996-7bc63f8f4c0c",
        "username": "najat-mansour",
        "firstName": "Najat",
        "lastName": "Mansour",
        "image_url": "https://example.com/profile.jpg"
      },
      ...
    ]
  },
  ...
]
```

#### 🔐 401 Unauthorized

```json
{
  "error": "Unauthorized. Token missing or invalid."
}
```

## <mark>Get Workspace by ID</mark>

### **Endpoint**

```http
GET /task-go/v1/workspaces/:workspaceId
```

### **Request Headers**

| Header        | Value          |
| ------------- | -------------- |
| Authorization | Bearer `<JWT>` |

### **Possible Responses**

#### ✅ 200 OK

```json
{
  "id": "9fc809a4-023f-4d94-87ee-574a62bc4a79",
  "name": "My Workspace",
  "description": "This is my main project workspace.",
  "members": [
    {
      "id": "d616abae-ab45-4d55-b996-7bc63f8f4c0c",
      "username": "najat-mansour",
      "firstName": "Najat",
      "lastName": "Mansour",
      "image_url": "https://example.com/profile.jpg"
    }
  ]
}
```

#### 🔐 401 Unauthorized

```json
{
  "error": "Unauthorized. Token missing or invalid."
}
```

#### ❌ 404 Not Found

```json
{
  "error": "Workspace not found."
}
```

## <mark>Delete Workspace</mark>

### **Endpoint**

```http
DELETE /task-go/v1/workspaces/:workspaceId
```

### **Request Headers**

| Header        | Value          |
| ------------- | -------------- |
| Authorization | Bearer `<JWT>` |

### **Possible Responses**

#### ✅ 200 No Content

```json
{
  "message": "Workspace deleted successfully."
}
```

#### 🔐 401 Unauthorized

```json
{
  "error": "Unauthorized. Token missing or invalid."
}
```

#### ❌ 404 Not Found

```json
{
  "error": "Workspace not found."
}
```

## <mark>Add User to Workspace</mark>

### **Endpoint**

```http
POST /task-go/v1/workspaces/:workspaceId/users
```

### **Request Headers**

| Header        | Value          |
| ------------- | -------------- |
| Authorization | Bearer `<JWT>` |

### **Request Body**

```json
{
  "userId": "a1a4fabc-1e11-4ec3-bb56-98c4fdfb8cd9"
}
```

### **Possible Responses**

#### ✅ 200 OK

```json
{
  "message": "User added to workspace successfully."
}
```

#### 🔐 401 Unauthorized

```json
{
  "error": "Unauthorized. Token missing or invalid."
}
```

#### ❌ 404 Not Found

```json
{
  "error": "Workspace not found."
}
```

#### ❌ 404 Not Found

```json
{
  "error": "User not found."
}
```

#### ⚠️ 409 Conflict

```json
{
  "error": "User is already a member of this workspace."
}
```