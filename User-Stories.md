# User Stories for NoteWorthy

## **Users**

### **Sign Up**
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
- When I'm on the `/signup` page(module):
  - I would like to be able to enter my email, username, and preferred password on a clearly laid-out form.
  - I would like the website to log me in upon successful completion of the sign-up form.
- **So that** I can seamlessly access the site's functionality.
- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
- **So that** I can try again without needing to refill forms I entered valid data into.

---

### **Log In**
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
- When I'm on the `/login` page(module):
  - I would like to be able to enter my email and password on a clearly laid-out form.
  - I would like the website to log me in upon successful completion of the log-in form.
- **So that** I can seamlessly access the site's functionality.
- When I enter invalid data on the log-in form:
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
- **So that** I can try again without needing to refill forms I entered valid data into.

---

### **Demo User**
As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
- When I'm on either the `/signup` or `/login` pages:
  - I can click on a **Demo User** button to log me in and allow me access as a normal user.
- **So that** I can test the site's features and functionality without needing to stop and enter credentials.

---

### **Log Out**
As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
- While on any page of the site:
  - I can log out of my account and be redirected to a page displaying recent **Notes** or **Tasks**.
- **So that** I can easily log out to keep my information secure.

---

## **Notebooks**

### **Create Notebooks**
As a logged-in user, I want to be able to create multiple notebooks to organize my notes.
- When I'm on the `/notebooks` page:
  - I can create a new notebook by providing a title and optional description.
  - I can place as many notes as I want into a notebook.
- **So that** I can organize my notes into meaningful categories.

---

### **View Notebooks**
As a logged-in user, I want to view all my notebooks and the notes they contain.
- When I'm on the `/notebooks` page:
  - I can see a list of all my notebooks.
  - I can click on a notebook to view its associated notes.
- **So that** I can easily access and manage my notes.

---

### **Edit Notebooks**
As a logged-in user, I want to be able to edit the title and description of my notebooks.
- When I'm on the `/notebooks/:id` page:
  - I can click an **Edit** button to update the notebook's title or description.
- **So that** I can keep my notebooks up to date.

---

### **Delete Notebooks**
As a logged-in user, I want to be able to delete a notebook.
- When I'm on the `/notebooks/:id` page(module):
  - I can click a **Delete** button to permanently remove the notebook and its associated notes.
- **So that** I can remove unnecessary or outdated notebooks.

---

## **Notes**

### **Create Notes**
As a logged-in user, I want to be able to create notes with a title and text content.
- When I'm on the `/notes/new` page(module):
  - I can create a new note by providing a title and adding text content.
  - I can assign the note to one or more notebooks.
  - I can add tags to the note.
- **So that** I can capture and organize my thoughts and ideas.

---

### **View Notes**
As a logged-in user, I want to view all my notes and their details.
- When I'm on the `/notes` page:
  - I can see a list of all my notes with their titles, associated notebooks, and tags.
  - I can click on a note to view its full content.
- **So that** I can easily access and review my notes.

---

### **Edit Notes**
As a logged-in user, I want to be able to edit the title, content, and tags of my notes.
- When I'm on the `/notes/:id` page:
  - I can click an **Edit** button to update the note's title, content, or tags.
- **So that** I can keep my notes accurate and up to date.

---

### **Delete Notes**
As a logged-in user, I want to be able to delete a note.
- When I'm on the `/notes/:id` page(module):
  - I can click a **Delete** button to permanently remove the note.
- **So that** I can remove unnecessary or outdated notes.

---

## **Tags**

### **Create Tags**
As a logged-in user, I want to be able to add unique tags to my notes.
- When I'm creating or editing a note:
  - I can add one or more tags to the note.
  - The same tag can be used on multiple notes.
- **So that** I can categorize and search for notes more effectively.

---

### **View Tags**
As a logged-in user, I want to view all my tags and the notes associated with them.
- When I'm on the `/tags` page(module):
  - I can see a list of all my tags.
  - I can click on a tag to view all notes associated with it.
- **So that** I can easily find notes by category.

---

### **Edit Tags**
As a logged-in user, I want to be able to edit the name of a tag.
- When I'm on the `/tags/:id` page:
  - I can click an **Edit** button to update the tag's name.
- **So that** I can keep my tags consistent and meaningful.

---

### **Delete Tags**
As a logged-in user, I want to be able to delete a tag.
- When I'm on the `/tags/:id` page:
  - I can click a **Delete** button to permanently remove the tag.
- **So that** I can remove unnecessary or outdated tags.

---

## **Tasks**

### **Create Tasks**
As a logged-in user, I want to be able to create tasks and post them to the main homepage.
- When I'm on the `/tasks/new` page(module):
  - I can create a new task by providing a title, description, and due date.
  - The task will be displayed on the main homepage.
- **So that** I can keep track of my to-do items.

---

### **View Tasks**
As a logged-in user, I want to view all my tasks on the main homepage.
- When I'm on the `/home` page:
  - I can see a list of all my tasks with their titles, descriptions, and due dates.
- **So that** I can stay organized and prioritize my work.

---

### **Edit Tasks**
As a logged-in user, I want to be able to edit the details of my tasks.
- When I'm on the `/tasks/:id` page:
  - I can click an **Edit** button to update the task's title, description, or due date.
- **So that** I can keep my tasks accurate and up to date.

---

### **Delete Tasks**
As a logged-in user, I want to be able to delete a task.
- When I'm on the `/tasks/:id` page(module):
  - I can click a **Delete** button to permanently remove the task.
- **So that** I can remove completed or unnecessary tasks.

---
