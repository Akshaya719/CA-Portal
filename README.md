# CA Portal – Project Management & Development

## Project Overview

**CA Portal** is a centralized web-based project designed to demonstrate software development planning, task management, collaboration, and Agile project management using GitHub, Asana, and Jira.

The project focuses on managing development requirements, tracking issues, organizing tasks, planning development phases, and monitoring sprint progress through industry-standard project management tools.

## Objectives

- Understand and implement GitHub repository management and collaboration.
- Track project requirements using GitHub Issues, Labels, Milestones, and Pull Requests.
- Manage development activities and team responsibilities using Asana.
- Apply Agile Scrum methodology using Jira.
- Organize requirements into Epics, User Stories, Tasks, and Bugs.
- Plan and execute sprints while monitoring project progress.
- Analyze team workload, task dependencies, and development velocity.

---

# 1. GitHub – Version Control & Collaboration

GitHub is used to manage the project's source code, track development requirements, and demonstrate collaborative development practices.

### Activities Performed

1. Created a GitHub repository named **CA Portal** with a README file.
2. Created at least 5 GitHub Issues representing different project requirements.
3. Created and applied appropriate labels:
   - `feature` – New functionality.
   - `bug` – Issues requiring fixes.
   - `high-priority` – Critical requirements.
4. Created two milestones:
   - **Phase 1: Planning & Initial Development**
   - **Phase 2: Feature Development & Testing**
5. Created a feature branch named `book-search-feature`.
6. Added or modified project files and committed the changes.
7. Created a Pull Request to merge the feature branch into `main`.
8. Successfully merged the Pull Request.

### Git Workflow

```bash
git clone <repository-url>
cd CA-Portal

git checkout -b book-search-feature

# Add or modify project files

git add .
git commit -m "Add book search feature"

git push origin book-search-feature
```

Create a Pull Request on GitHub and merge it into the `main` branch.

---

# 2. Asana – Task & Team Management

Asana is used to organize project activities, assign responsibilities, monitor deadlines, and track team progress.

### Activities Performed

1. Created an Asana project named **CA Portal**.
2. Created at least 6 development tasks.
3. Added 2 subtasks under two major tasks.
4. Assigned tasks to appropriate team members.
5. Set deadlines for all tasks.
6. Defined at least 2 task dependencies.
7. Used the Timeline view to visualize project scheduling.
8. Analyzed workload distribution among team members.
9. Updated the progress of at least 3 tasks.

### Sample Project Tasks

| Task | Description |
|---|---|
| Requirement Analysis | Identify project requirements |
| UI/UX Design | Design portal interfaces |
| User Authentication | Implement login and registration |
| Book Search | Develop book search functionality |
| Database Setup | Design and configure database |
| Testing | Perform functional testing |

### Task Management Features

- Task assignment and ownership.
- Subtask management.
- Due dates and scheduling.
- Task dependencies.
- Timeline visualization.
- Workload distribution.
- Progress tracking.

---

# 3. Jira – Agile Scrum Project Management

Jira is used to implement Agile Scrum methodology, organize the product backlog, manage sprints, and track development activities.

### Activities Performed

1. Created a Scrum project named **CA Portal**.
2. Created at least 2 Epics.
3. Created at least 4 User Stories.
4. Created at least 5 Tasks.
5. Organized the Product Backlog by assigning:
   - Priority levels.
   - Story points.
   - Team members.
6. Created two development sprints.
7. Assigned relevant User Stories and Tasks to each sprint.
8. Defined sprint goals.
9. Started Sprint 1.
10. Tracked issues through the following workflow:

   `To Do → In Progress → Done`

11. Created at least 2 Bugs.
12. Added a new requirement to demonstrate backlog change management.

### Sample Epics

- **Epic 1: User Management**
  - User Registration
  - User Login
  - Profile Management

- **Epic 2: Book Management**
  - Search Books
  - View Book Details
  - Manage Book Records

### Sprint Planning

| Sprint | Focus | Goal |
|---|---|---|
| Sprint 1 | Core Development | Complete authentication and initial portal setup |
| Sprint 2 | Feature Development & Testing | Complete book