# Noteworthy API Documentation

## Notebooks Routes

---

### 1. Get All Notebooks
Returns all the notebooks owned by the current user.

- **Require Authentication**: `true`

**Request:**

- **Method**: `GET`
- **Route Path**: `/api/notebooks`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:
  ```json
  Content-Type: application/json
  ```
Body:

```json
Copy
{
  "Notebooks": [
    {
      "id": 1,
      "name": "Work Notes",
      "user_id": 1,
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
  ]
}
```

### 2. Create a Notebook
Creates and returns a new notebook.

- **Require Authentication**: `true`

**Request:**

- **Method**: `POST`
- **Route Path**: `/api/notebooks`
- **Headers**:
  ```json
  Content-Type: application/json
  ```
Body:

```json
Copy
{
  "name": "Work Notes"
}
```
Successful Response:

Status Code: 201

Headers:

```json
Copy
Content-Type: application/json

```
Body:

```json
Copy
{
  "id": 1,
  "name": "Work Notes",
  "user_id": 1,
  "createdAt": "2023-10-01T12:00:00Z",
  "updatedAt": "2023-10-01T12:00:00Z"
}
```

### 3. Edit a Notebook
Updates and returns an existing notebook.

- **Require Authentication**: `true`
- **Require Proper Authorization**: Notebook must belong to the current user

**Request:**

- **Method**: `PUT`
- **Route Path**: `/api/notebooks/:notebookId`
- **Headers**:
  ```json
  Content-Type: application/json
  ```

Body:

```json
Copy
{
  "name": "Updated Work Notes"
}
```

Successful Response:

Status Code: 200

Headers:

```json
Copy
Content-Type: application/json
```

Body:

```json
Copy
{
  "id": 1,
  "name": "Updated Work Notes",
  "user_id": 1,
  "createdAt": "2023-10-01T12:00:00Z",
  "updatedAt": "2023-10-02T10:00:00Z"
}
```

Error Response: Notebook not found:

Status Code: 404

Headers:

```json
Copy
Content-Type: application/json
```

Body:

```json
Copy
{
  "message": "Notebook couldn't be found"
}
```

### 4. Delete a Notebook
Deletes an existing notebook.

- **Require Authentication**: `true`
- **Require Proper Authorization**: Notebook must belong to the current user

**Request:**

- **Method**: `DELETE`
- **Route Path**: `/api/notebooks/:notebookId`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:
  ```json
  Content-Type: application/json
  ```
Body:

```json
Copy
{
  "message": "Successfully deleted"
}
```
Error Response: Notebook not found:

Status Code: 404

Headers:

```json
Copy
Content-Type: application/json
```

Body:

```json
Copy
{
  "message": "Notebook couldn't be found"
}
```
## Tasks

### Get all user's tasks

Returns all the tasks belonging to the user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/tasks/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Tasks": [
        {
          "id": 1,
          "title": "Example",
          "description": "This is an example task",
          "due_date": "12/01/2025",
          "completed": false,
          "notebook_id": 1
        },
        {
          "id": 2,
          "title": "Example 2",
          "description": "This is also an example task",
          "due_date": "12/02/2025",
          "completed": false,
          "notebook_id": 2
        }
      ]
    }
    ```

### Get all tasks within a notebook

Returns all the tasks assigned to a notebook.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/notebooks/:notebookId/tasks
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Tasks": [
        {
          "id": 1,
          "title": "Example",
          "description": "This is an example task",
          "due_date": "12/01/2025",
          "completed": false,
          "notebook_id": 1
        },
        {
          "id": 2,
          "title": "Example 2",
          "description": "This is also an example task",
          "due_date": "12/02/2025",
          "completed": false,
          "notebook_id": 2
        }
      ]
    }
    ```

### Create a Task

Creates and returns a new task.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/tasks
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "title": "Example Task",
      "description": "Create an example task",
      "due_date": "12/01/2025",
      "completed": false,
      "notebook_id": 1
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "title": "Example Task",
      "description": "Create an example task",
      "due_date": "12/01/2025",
      "completed": false,
      "notebook_id": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title is required"
      }
    }
    ```

### Edit a Task

Updates and returns an existing task.

- Require Authentication: true
- Require proper authorization: Task must belong to the current user
- Request

  - Method: PUT
  - URL: /api/tasks/:taskId
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "title": "Example Task",
    "description": "Create an example task",
    "due_date": "12/01/2025",
    "completed": false,
    "notebook_id": 1
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "title": "Example Task",
      "description": "Create an example task",
      "due_date": "12/01/2025",
      "completed": false,
      "notebook_id": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title is required"
      }
    }
    ```

- Error response: Couldn't find a Task with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Task couldn't be found"
    }
    ```

### Delete a Task

Deletes an existing task.

- Require Authentication: true
- Require proper authorization: Task must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/tasks/:taskId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a Task with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Task couldn't be found"
    }
    ```

### Tags API Routes

#### Get All Tags on a Note

**GET** `/api/tags/:noteId`

- **Require Authentication**: True
- **Description**: Retrieve all tags for a specific note.
- **Response** (200 OK):
  ```json
  [
    "string"
  ]
  ```

#### Add Tag to a Note

**POST** `/api/tags/:noteId`

- **Require Authentication**: True
- **Description**: Add a tag to a specific note.
- **Request Body**:
  ```json
  {
    "tag": "string"
  }
  ```
- **Response** (201 Created):
  ```json
  {
    "message": "Tag added successfully.",
    "tags": ["string"]
  }
  ```

#### Delete Tag from a Note

**DELETE** `/api/tags/:noteId`

- **Require Authentication**: True
- **Description**: Remove a tag from a specific note.
- **Request Body**:
  ```json
  {
    "tag": "string"
  }
  ```
- **Response** (200 OK):
  ```json
  {
    "message": "Tag removed successfully.",
    "tags": ["string"]
  }
  ```

