# Frontend API Routes for NoteWorthy

## Users

### 1. Sign Up
- **Route**: `/signup`
- **Description**: Allows unregistered users to sign up for the website.
- **Functionality**:
  - Users can enter their email, username, and password.
  - Successful sign-up logs the user in automatically.
  - Invalid data displays validation errors and repopulates valid fields (except password).

---

### 2. Log In
- **Route**: `/login`
- **Description**: Allows registered users to log in to the website.
- **Functionality**:
  - Users can enter their email and password.
  - Successful login grants access to the site's functionality.
  - Invalid data displays validation errors and repopulates valid fields (except password).

---

### 3. Demo User
- **Routes**: `/signup` and `/login`
- **Description**: Allows unregistered users to access the site as a guest.
- **Functionality**:
  - A "Demo User" button logs the user in as a guest.
  - Grants access to all site features without requiring credentials.

---

### 4. Log Out
- **Route**: Accessible from any page (via navigation bar)
- **Description**: Allows logged-in users to log out.
- **Functionality**:
  - Clicking the "Log Out" button logs the user out.
  - Redirects to a page displaying recent Notes or Tasks.

---

## Notebooks

### 1. Create Notebooks
- **Route**: `/notebooks`
- **Description**: Allows logged-in users to create new notebooks.
- **Functionality**:
  - Users can provide a title and optional description.
  - Notebooks can contain multiple notes.

---

### 2. View Notebooks
- **Route**: `/notebooks`
- **Description**: Allows logged-in users to view all their notebooks and associated notes.
- **Functionality**:
  - Displays a list of all notebooks.
  - Clicking a notebook shows its associated notes.

---

### 3. Edit Notebooks
- **Route**: `/notebooks/:id`
- **Description**: Allows logged-in users to edit notebook details.
- **Functionality**:
  - Users can update the title or description of a notebook.

---

### 4. Delete Notebooks
- **Route**: `/notebooks/:id`
- **Description**: Allows logged-in users to delete a notebook.
- **Functionality**:
  - Clicking "Delete" removes the notebook and its associated notes permanently.

---

## Notes

### 1. Create Notes
- **Route**: `/notes/new`
- **Description**: Allows logged-in users to create new notes.
- **Functionality**:
  - Users can provide a title, text content, and assign the note to one or more notebooks.
  - Tags can be added to the note.

---

### 2. View Notes
- **Route**: `/notes`
- **Description**: Allows logged-in users to view all their notes.
- **Functionality**:
  - Displays a list of notes with titles, associated notebooks, and tags.
  - Clicking a note shows its full content.

---

### 3. Edit Notes
- **Route**: `/notes/:id`
- **Description**: Allows logged-in users to edit note details.
- **Functionality**:
  - Users can update the title, content, or tags of a note.

---

### 4. Delete Notes
- **Route**: `/notes/:id`
- **Description**: Allows logged-in users to delete a note.
- **Functionality**:
  - Clicking "Delete" removes the note permanently.

---

## Tags

### 1. Create Tags
- **Routes**: `/notes/new` and `/notes/:id` (edit)
- **Description**: Allows logged-in users to add tags to notes.
- **Functionality**:
  - Users can add one or more unique tags to a note.
  - Tags can be reused across multiple notes.

---

### 2. View Tags
- **Route**: `/tags`
- **Description**: Allows logged-in users to view all tags and associated notes.
- **Functionality**:
  - Displays a list of all tags.
  - Clicking a tag shows all notes associated with it.

---

### 3. Edit Tags
- **Route**: `/tags/:id`
- **Description**: Allows logged-in users to edit tag names.
- **Functionality**:
  - Users can update the name of a tag.

---

### 4. Delete Tags
- **Route**: `/tags/:id`
- **Description**: Allows logged-in users to delete a tag.
- **Functionality**:
  - Clicking "Delete" removes the tag permanently.

---

## Tasks

### 1. Create Tasks
- **Route**: `/tasks/new`
- **Description**: Allows logged-in users to create new tasks.
- **Functionality**:
  - Users can provide a title, description, and due date.
  - Tasks are displayed on the main homepage.

---

### 2. View Tasks
- **Route**: `/home`
- **Description**: Allows logged-in users to view all their tasks.
- **Functionality**:
  - Displays a list of tasks with titles, descriptions, and due dates.

---

### 3. Edit Tasks
- **Route**: `/tasks/:id`
- **Description**: Allows logged-in users to edit task details.
- **Functionality**:
  - Users can update the title, description, or due date of a task.

---

### 4. Delete Tasks
- **Route**: `/tasks/:id`
- **Description**: Allows logged-in users to delete a task.
- **Functionality**:
  - Clicking "Delete" removes the task permanently.

---
