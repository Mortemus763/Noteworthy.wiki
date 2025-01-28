# Frontend API Routes for NoteWorthy (Nested Structure)

## Notebooks

### 1. Create Notebooks
- **Route**: `/notebooks/new`
- **Description**: Allows logged-in users to create new notebooks.
- **Functionality**:
  - Users can provide a title and optional description.

---

### 2. View All Notebooks
- **Route**: `/notebooks`
- **Description**: Allows logged-in users to view all their notebooks.
- **Functionality**:
  - Displays a list of all notebooks.

---

### 3. View a Specific Notebook
- **Route**: `/notebooks/:notebookId`
- **Description**: Allows logged-in users to view a specific notebook and its contents.
- **Functionality**:
  - Displays the notebook's details, including associated notes, tasks, and tags.

---

### 4. Edit a Notebook
- **Route**: `/notebooks/:notebookId/edit`
- **Description**: Allows logged-in users to edit notebook details.
- **Functionality**:
  - Users can update the title or description of a notebook.

---

### 5. Delete a Notebook
- **Route**: `/notebooks/:notebookId/delete`
- **Description**: Allows logged-in users to delete a notebook.
- **Functionality**:
  - Clicking "Delete" removes the notebook and all its associated notes, tasks, and tags.

---

## Notes (Nested under Notebooks)

### 1. Create a Note
- **Route**: `/notebooks/:notebookId/notes/new`
- **Description**: Allows logged-in users to create new notes within a notebook.
- **Functionality**:
  - Users can provide a title, text content, and assign tags.

---

### 2. View All Notes in a Notebook
- **Route**: `/notebooks/:notebookId/notes`
- **Description**: Allows logged-in users to view all notes within a notebook.
- **Functionality**:
  - Displays a list of notes with titles and tags.

---

### 3. View a Specific Note
- **Route**: `/notebooks/:notebookId/notes/:noteId`
- **Description**: Allows logged-in users to view a specific note.
- **Functionality**:
  - Displays the note's full content and associated tags.

---

### 4. Edit a Note
- **Route**: `/notebooks/:notebookId/notes/:noteId/edit`
- **Description**: Allows logged-in users to edit note details.
- **Functionality**:
  - Users can update the title, content, or tags of a note.

---

### 5. Delete a Note
- **Route**: `/notebooks/:notebookId/notes/:noteId/delete`
- **Description**: Allows logged-in users to delete a note.
- **Functionality**:
  - Clicking "Delete" removes the note permanently.

---

## Tasks (Nested under Notebooks)

### 1. Create a Task
- **Route**: `/notebooks/:notebookId/tasks/new`
- **Description**: Allows logged-in users to create new tasks within a notebook.
- **Functionality**:
  - Users can provide a title, description, and due date.

---

### 2. View All Tasks in a Notebook
- **Route**: `/notebooks/:notebookId/tasks`
- **Description**: Allows logged-in users to view all tasks within a notebook.
- **Functionality**:
  - Displays a list of tasks with titles, descriptions, and due dates.

---

### 3. View a Specific Task
- **Route**: `/notebooks/:notebookId/tasks/:taskId`
- **Description**: Allows logged-in users to view a specific task.
- **Functionality**:
  - Displays the task's full details.

---

### 4. Edit a Task
- **Route**: `/notebooks/:notebookId/tasks/:taskId/edit`
- **Description**: Allows logged-in users to edit task details.
- **Functionality**:
  - Users can update the title, description, or due date of a task.

---

### 5. Delete a Task
- **Route**: `/notebooks/:notebookId/tasks/:taskId/delete`
- **Description**: Allows logged-in users to delete a task.
- **Functionality**:
  - Clicking "Delete" removes the task permanently.

---

## Tags (Nested under Notebooks)

### 1. Create a Tag
- **Route**: `/notebooks/:notebookId/tags/new`
- **Description**: Allows logged-in users to create new tags within a notebook.
- **Functionality**:
  - Users can provide a name for the tag.

---

### 2. View All Tags in a Notebook
- **Route**: `/notebooks/:notebookId/tags`
- **Description**: Allows logged-in users to view all tags within a notebook.
- **Functionality**:
  - Displays a list of tags and associated notes.

---

### 3. View a Specific Tag
- **Route**: `/notebooks/:notebookId/tags/:tagId`
- **Description**: Allows logged-in users to view a specific tag.
- **Functionality**:
  - Displays all notes associated with the tag.

---

### 4. Edit a Tag
- **Route**: `/notebooks/:notebookId/tags/:tagId/edit`
- **Description**: Allows logged-in users to edit tag details.
- **Functionality**:
  - Users can update the name of the tag.

---

### 5. Delete a Tag
- **Route**: `/notebooks/:notebookId/tags/:tagId/delete`
- **Description**: Allows logged-in users to delete a tag.
- **Functionality**:
  - Clicking "Delete" removes the tag permanently.

---
