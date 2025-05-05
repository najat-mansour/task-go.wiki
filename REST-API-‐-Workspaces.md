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

## <mark>Get All Workspaces by User ID</mark>

### **Endpoint**

```http
GET /task-go/v1/users/{userId}/workspaces
```

### **Path Parameters**

| Parameter | Description      |
| --------- | ---------------- |
| `userId`  | UUID of the user |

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
    "name": "Team Workspace",
    "description": "A shared space for team collaboration.",
    "members": [
      {
        "id": "d616abae-ab45-4d55-b996-7bc63f8f4c0c",
        "username": "najat-mansour",
        "firstName": "Najat",
        "lastName": "Mansour",
        "image_url": "https://example.com/profile.jpg"
      },
      ...
    ],
    "groups": [
      {
        "id": "d1b3a174-7c70-4a1f-9ab3-bec7ccf2c745",
        "workspace_id": "a3b12f20-ff5b-4a2d-95d7-17b1f5c6c25f",
        "name": "Q2 Launch",
        "color": "#4287f5",
        "description": "Tasks for launching Q2 features",
        "tasks": [
          {
            "id": "f0a7319b-1cb9-4a55-bca3-2d880d1e8a6a",
            "group_id": "d1b3a174-7c70-4a1f-9ab3-bec7ccf2c745",
            "name": "Landing Page Design",
            "description": "Design the Q2 campaign landing page",
            "status": "IN_PROGRESS",
            "priority": "HIGH",
            "starting_timestamp": "2025-04-01T09:00:00Z",
            "ending_timestamp": "2025-04-10T18:00:00Z",
            "is_favorite": true,
            "owner": {
              "id": "e2b29d80-2e55-46c4-a7d9-120f3dfe8c1d",
              "first_name": "Najat",
              "last_name": "Mansour",
              "username": "najat.mansour",
              "image_url": "https://example.com/images/najat_mansour.jpg"
            },
            "sub_tasks": [
              {
                "id": "d78339a3-1fb8-4419-a765-d98ae6b7720f",
                "task_id": "f0a7319b-1cb9-4a55-bca3-2d880d1e8a6a",
                "name": "Header Section",
                "description": "Create and review the header with marketing",
                "status": "IN_PROGRESS",
                "priority": "MEDIUM",
                "starting_timestamp": "2025-04-01T10:00:00Z",
                "ending_timestamp": "2025-04-03T17:00:00Z"
              },
              ...
            ]
          },
          ...
        ]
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

#### ❌ 404 Not Found

```json
{
  "error": "User not found."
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
    },
    ...
  ],
  "groups": [
      {
        "id": "d1b3a174-7c70-4a1f-9ab3-bec7ccf2c745",
        "workspace_id": "a3b12f20-ff5b-4a2d-95d7-17b1f5c6c25f",
        "name": "Q2 Launch",
        "color": "#4287f5",
        "description": "Tasks for launching Q2 features",
        "tasks": [
          {
            "id": "f0a7319b-1cb9-4a55-bca3-2d880d1e8a6a",
            "group_id": "d1b3a174-7c70-4a1f-9ab3-bec7ccf2c745",
            "name": "Landing Page Design",
            "description": "Design the Q2 campaign landing page",
            "status": "IN_PROGRESS",
            "priority": "HIGH",
            "starting_timestamp": "2025-04-01T09:00:00Z",
            "ending_timestamp": "2025-04-10T18:00:00Z",
            "is_favorite": true,
            "owner": {
              "id": "e2b29d80-2e55-46c4-a7d9-120f3dfe8c1d",
              "first_name": "Najat",
              "last_name": "Mansour",
              "username": "najat.mansour",
              "image_url": "https://example.com/images/najat_mansour.jpg"
            },
            "sub_tasks": [
              {
                "id": "d78339a3-1fb8-4419-a765-d98ae6b7720f",
                "task_id": "f0a7319b-1cb9-4a55-bca3-2d880d1e8a6a",
                "name": "Header Section",
                "description": "Create and review the header with marketing",
                "status": "IN_PROGRESS",
                "priority": "MEDIUM",
                "starting_timestamp": "2025-04-01T10:00:00Z",
                "ending_timestamp": "2025-04-03T17:00:00Z"
              },
              ...
            ]
          },
          ...
        ]
      },
      ...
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

#### ✅ 200 OK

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
  "userId": "d616abae-ab45-4d55-b996-7bc63f8f4c0c"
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